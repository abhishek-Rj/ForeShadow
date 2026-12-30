# Linux Recorder Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A background recorder for this Linux machine that saves the last 10 minutes of screen as an MP4.

**Architecture:** Platform code delivers frames to a shared core that paces, encodes and stores them as 2-second segments. Saving joins those segments without re-encoding.

**Tech Stack:** C++20, CMake + Ninja, FFmpeg libraries, PipeWire, libportal, GoogleTest. All are installed.

**Spec:** [ForeShadow design](../specs/2026-12-24-foreshadow-design.md), with internals in [architecture](../../architecture.md)

## Global Constraints

- Values come from spec section 5, exactly.
- `src/core` includes no PipeWire, GLib or Unix-only headers.
- Every FFmpeg, PipeWire and GLib object is owned by an RAII type.
- Every queue has a fixed size. The PipeWire callback never waits.
- All times are `std::chrono::nanoseconds` from `std::chrono::steady_clock`.
- Fatal errors throw `std::runtime_error` with a message a user can act on.
- Teaching: explain each task's **Learn** topics before coding. Stop after each task so the user can run it.

## Review Focus

1. Screen is still for minutes: the clip keeps its true length (Task 4).
2. Save within the first second: clear error or a short valid clip, never a broken file (Tasks 3, 6).
3. Disk fills during a save: no partial MP4 remains and recording continues (Task 7).
4. "Stop sharing" clicked: recording stays stopped (Task 7).
5. Pause longer than 10 minutes: old video is dropped, not kept as an hours-long frozen clip (Task 2).

## File map

```
CMakeLists.txt                    foreshadow_core, foreshadow, foreshadow_tests
src/main.cpp                      command-line entry
src/core/frame.h                  Frame, PixelFormat, Nanos
src/core/encoded_packet.h         EncodedPacket, StreamInfo
src/core/encoder.{h,cpp}
src/core/segment_ring.{h,cpp}
src/core/clip_writer.{h,cpp}
src/core/frame_mailbox.h
src/core/pacer.h
src/core/capture_source.h
src/core/recorder.{h,cpp}
src/platform/linux/portal_session.{h,cpp}
src/platform/linux/pipewire_capture.{h,cpp}
src/platform/linux/control_socket.{h,cpp}
src/platform/linux/paths.{h,cpp}
tests/<part>_test.cpp             one per part
tests/support/fakes.h             FakeSource, make_test_frame
```

Test command for every task: `cmake --build build && ctest --test-dir build --output-on-failure`

### Task 1: Encode generated frames

**Learn:** codecs, keyframes, timestamps, wrapping C libraries with RAII.

**Files:** `CMakeLists.txt`, `.gitignore` (replace `/target` with `/build`), `frame.h`, `encoded_packet.h`, `encoder.{h,cpp}`, `tests/encoder_test.cpp`, `tests/support/fakes.h`

**Produces:**
```cpp
using Nanos = std::chrono::nanoseconds;
enum class PixelFormat { BGRx, BGRA, RGBx, RGBA };
struct Frame { int width, height, stride; PixelFormat format; std::vector<std::byte> pixels; };
using FramePtr = std::shared_ptr<const Frame>;
struct EncodedPacket { std::vector<std::byte> data; Nanos pts; bool keyframe; };
struct StreamInfo { int width, height; std::vector<std::byte> extradata; };
struct EncoderConfig { int fps = 60; int64_t bitrate = 15'000'000, max_bitrate = 25'000'000; };
class Encoder {
 public:
  Encoder(const EncoderConfig&, int width, int height, PixelFormat);
  std::vector<EncodedPacket> encode(const Frame&, Nanos pts, bool force_keyframe);
  std::vector<EncodedPacket> flush();
  const StreamInfo& stream_info() const;
};
FramePtr make_test_frame(int width, int height, int index);  // moving block, in fakes.h
```

- [ ] Set up CMake with the three targets; confirm an empty test run succeeds.
- [ ] Write failing tests using 120 frames at 1920x1080, 1/60 s apart:
  - `EncodesEveryFrame`: 120 packets after `flush()`; pts strictly increase and match the input within 1/90000 s.
  - `ForcedKeyframesAreHonoured`: force frames 0 and 60; packets 0 and 60 have `keyframe == true`.
  - `HasExtradata`: `stream_info().extradata` is not empty.
  - If NVENC cannot open, call `GTEST_SKIP()` with the reason.
- [ ] Run and see them fail.
- [ ] Implement with `h264_nvenc`: time base 1/90000, `rc=vbr`, `forced-idr=1`, `max_b_frames=0`, lookahead off, `delay=0`, `gop_size=600`, `AV_CODEC_FLAG_GLOBAL_HEADER`. Copy rows respecting `stride`.
- [ ] Run and see them pass, **not skipped**, on this machine.
- [ ] Commit: `feat: add NVENC encoder`

### Task 2: Rolling segment buffer

**Learn:** ring buffers, shared ownership, binary file formats.

**Files:** `segment_ring.{h,cpp}`, `tests/segment_ring_test.cpp`

**Consumes:** `EncodedPacket`, `Nanos`

**Produces:**
```cpp
struct RingConfig { std::filesystem::path dir; Nanos window = 600s; Nanos segment = 2s; };
class Segment;  // owns one file; the destructor deletes it
struct SegmentView { std::shared_ptr<const Segment> segment; uint64_t readable_bytes; };
class SegmentReader {
 public:
  explicit SegmentReader(const SegmentView&);
  std::optional<EncodedPacket> next();  // nullopt at the end or at an incomplete record
};
class SegmentRing {  // thread-safe
 public:
  explicit SegmentRing(RingConfig);     // creates dir, deletes leftover *.seg files
  bool needs_keyframe(Nanos pts) const; // true when empty or the current segment is >= 2 s old
  void append(const EncodedPacket&);
  std::vector<SegmentView> snapshot();  // includes the segment still being written
  void clear();
  Nanos buffered() const;
  uint64_t bytes_on_disk() const;
};
```

- [ ] Write failing tests with fake packets, a 10 s window and 2 s segments:
  - `RoundTripsPackets`: data, pts and keyframe flag survive.
  - `SplitsOnlyOnKeyframes`: every segment's first packet is a keyframe.
  - `DropsLeadingNonKeyframes`: packets before the first keyframe are ignored.
  - `ExpiresOldSegments`: after 60 s of packets, `buffered()` is between 9 and 12 s and expired files are gone.
  - `SnapshotSurvivesExpiry`: hold a snapshot, append 60 s more, and it still reads fully; releasing it deletes its files.
  - `LongGapDropsOldVideo`: append 10 s, jump 1 hour, append 1 s; `buffered()` is under 2 s.
  - `TruncatedRecordStopsCleanly`: cut a file mid-record; the reader returns earlier packets, then `nullopt`.
  - `DeletesLeftoversAtStart`: an old `.seg` file is gone after construction.
- [ ] Run and see them fail.
- [ ] Implement. Expire the front segment while its last pts <= newest pts - window. `snapshot()` flushes the current file and records its size. Never hold the lock while reading segment data.
- [ ] Run and see them pass.
- [ ] Commit: `feat: add rolling segment buffer`

### Task 3: Write clips

**Learn:** containers versus codecs, muxing, safe file writing.

**Files:** `clip_writer.{h,cpp}`, `tests/clip_writer_test.cpp`

**Consumes:** `SegmentView`, `SegmentReader`, `StreamInfo`

**Produces:**
```cpp
struct ClipResult { std::filesystem::path path; Nanos duration; int64_t packets; };
ClipResult write_clip(std::span<const SegmentView>, const StreamInfo&, const std::filesystem::path& out);
```

- [ ] Write failing tests, reading results back through libavformat:
  - `WritesPlayableMp4`: encode 5 s of test frames through a ring; the clip has one 1920x1080 H.264 stream, starts at 0 on a keyframe, lasts 5 s ± 0.1 s, and every frame decodes.
  - `EmptyInputThrows`: message is `nothing recorded yet`; no file is created.
  - `FailureLeavesNoFile`: an unwritable output folder throws; no `.mp4` or `.part` remains.
  - `SkipsDamagedTail`: a truncated middle segment still gives a clip with increasing timestamps.
- [ ] Run and see them fail.
- [ ] Implement with the `mp4` muxer: name the format explicitly because the file ends in `.part`, subtract the first pts, set `dts = pts`, and rename on success.
- [ ] Run and see them pass. Play one clip in VLC.
- [ ] Commit: `feat: write clips from segments`

### Task 4: Pacing and the recorder

**Learn:** threads, mutexes, condition variables, back-pressure.

**Files:** `frame_mailbox.h`, `pacer.h`, `capture_source.h`, `recorder.{h,cpp}`, `tests/pacer_test.cpp`, `tests/recorder_test.cpp`

**Consumes:** Tasks 1 to 3

**Produces:**
```cpp
class FrameMailbox { public: void put(FramePtr); FramePtr take(); uint64_t dropped() const; };  // take(): null if nothing new
class Pacer {
 public:
  explicit Pacer(Nanos idle_repeat = 1s);
  bool should_encode(Nanos now, bool has_new_frame);  // called once per 1/60 s tick
};
class CaptureSource {
 public:
  using OnFrame = std::function<void(FramePtr)>;
  using OnStopped = std::function<void(std::string reason)>;
  virtual ~CaptureSource() = default;
  virtual void start(OnFrame, OnStopped) = 0;
  virtual void stop() = 0;
};
enum class RecorderState { Recording, Paused, Failed };
struct RecorderStatus { RecorderState state; std::string reason; Nanos buffered; uint64_t bytes, dropped; };
struct RecorderConfig { EncoderConfig encoder; RingConfig ring; std::filesystem::path clip_dir; };
class Recorder {
 public:
  Recorder(RecorderConfig, std::unique_ptr<CaptureSource>);
  void start(); void pause(); void resume(); void stop();
  std::future<ClipResult> save();  // snapshot now, write on the save thread, one at a time
  RecorderStatus status() const;
};
```

- [ ] Write failing tests:
  - `Pacer`: new frame gives true; no new frame gives false until 1 s after the last encode, then true.
  - `FrameMailbox`: two puts then a take gives the second frame; `dropped()` is 1.
  - `StillScreenKeepsTrueLength`: the source sends one frame, then nothing for 5 s; the clip lasts 5 s ± 1.1 s.
  - `SaveDoesNotStopRecording`: two quick saves both succeed with different names, and `buffered()` keeps growing.
  - `ResolutionChangeStartsFresh`: 1280x720 then 1920x1080; the clip contains only 1920x1080.
  - `EncoderFailureIsReported`: state is `Failed` with a non-empty reason; no hang or crash.
- [ ] Run and see them fail.
- [ ] Implement. Ask `ring.needs_keyframe(now)` before each encode and use tick time as pts. Tick with `sleep_until`; after a late tick, skip ahead rather than catching up in a burst.
- [ ] Run and see them pass, including a build with `-fsanitize=thread`.
- [ ] Commit: `feat: add recorder pipeline`

### Task 5: Capture the real screen, then measure

**Learn:** Wayland's security model, D-Bus portals, PipeWire streams.

**Files:** `portal_session.{h,cpp}`, `pipewire_capture.{h,cpp}`, `paths.{h,cpp}`, `src/main.cpp`

**Consumes:** `CaptureSource`, `Recorder`

**Produces:**
```cpp
struct PortalStream { int pipewire_fd; uint32_t node_id; };
class PortalSession { public: PortalStream open(); void close(); void on_closed(std::function<void()>); };
class PipeWireCapture : public CaptureSource { /* owns a PortalSession */ };
struct Paths { std::filesystem::path segments, clips, restore_token, socket; };
Paths default_paths();
```

- [ ] Implement `PortalSession` with libportal on its own thread and `GMainContext`, so `open()` blocks its caller: one monitor, cursor embedded, persistent permission, restore token saved.
- [ ] Implement `PipeWireCapture`: `pw_thread_loop`, mappable shared memory only, `maxFramerate` 60/1. Copy each buffer, honouring its stride and offset, then return it immediately.
- [ ] Add `foreshadow run --clip-on-exit`: records until Ctrl+C, then writes one clip.
- [ ] Check by hand: GNOME asks once, the second run does not ask, colours and text look right, and the clip plays.
- [ ] Measure for 5 minutes idle, with a video, and with a game: `pidstat -p <pid> 5`, `nvidia-smi dmon -s u`, and in-game FPS with and without ForeShadow. Record results in `docs/performance.md`.
- [ ] **Decision point:** if spec section 6 targets are missed, stop and discuss DMA-BUF with the user before continuing.
- [ ] Commit: `feat: capture GNOME screen through PipeWire`

### Task 6: Save on demand (first usable version)

**Learn:** inter-process communication, signals, clean shutdown.

**Files:** `control_socket.{h,cpp}`, `src/main.cpp`, `README.md`, `tests/control_socket_test.cpp`

**Produces:**
```cpp
using CommandHandler = std::function<std::string(std::string_view command)>;
class ControlServer { public: ControlServer(std::filesystem::path, CommandHandler); void stop(); };
std::string send_command(const std::filesystem::path& socket, std::string_view command);
```
Protocol: one line each way. Request: `save`, `pause`, `resume`, `status` or `quit`. Reply: `ok <text>` or `error <text>`. The server runs its own accept thread and one thread per client (4 at most), so a handler may wait for a save to finish.

- [ ] Write failing tests:
  - `RoundTrip`: a command reaches the handler and its reply returns.
  - `UnknownCommand`: reply is `error unknown command`.
  - `StaleSocketIsReplaced`: a dead socket file does not block startup.
  - `SecondInstanceRefused`: throws `ForeShadow is already running`.
  - `SlowClientDoesNotBlockOthers`: a client that sends nothing does not delay `status` beyond 1 s.
  - `StatusAnswersDuringSave`: while one handler call is blocked, a second client's `status` still gets its reply.
- [ ] Run and see them fail; implement; run and see them pass.
- [ ] Connect the commands in `main.cpp`. A failed command prints to stderr and exits with 1. Ctrl+C behaves like `quit` and deletes the buffer. Remove `--clip-on-exit`.
- [ ] Check by hand: `save` immediately after `run` gives a short clip or `nothing recorded yet`.
- [ ] Document install steps and the GNOME custom shortcut in `README.md`.
- [ ] Full check: show an on-screen clock for 12 minutes, save, and confirm the last 10 are present. `ffmpeg -v error -i clip.mp4 -f null -` prints nothing.
- [ ] Commit: `feat: add save, pause and status commands`

### Task 7: Hardening

**Learn:** failure handling, long-run testing.

**Files:** `recorder.{h,cpp}`, `pipewire_capture.cpp`, `tests/recorder_test.cpp`

**Produces:** `RecorderConfig::free_space`, a `std::function<uint64_t(const std::filesystem::path&)>` that tests can replace; defaults to `std::filesystem::space(path).available`.

- [ ] Write failing tests:
  - `LowDiskPauses`: 4 GB free gives `Paused` with a reason naming disk space.
  - `SaveRefusedWhenClipWontFit`: error returned, no file left, still recording.
  - `SourceStoppedStaysPaused`: after `OnStopped`, state is `Paused` and `start()` is not called again until `resume()`.
- [ ] Run and see them fail; implement, checking disk space when each segment starts; run and see them pass.
- [ ] Check by hand: stop sharing from GNOME, lock and unlock, suspend and resume, change resolution. Record what GNOME does in `README.md`.
- [ ] Run for 4 hours: memory stays flat, the buffer stays near 1.1 GB (up to about 1.9 GB at peak bitrate), and saving still works.
- [ ] Commit: `feat: handle disk, session and display changes`

## After this plan

Windows gets its own design and plan, reusing `src/core`.
