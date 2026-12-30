# ForeShadow Architecture

How the recorder works inside, from process start to a saved clip.

**Status:** this describes the design. No code exists yet. Items marked *(verify)* depend on library or
desktop behaviour that must be confirmed while building. Behaviour and fixed values are defined in the
[design](superpowers/specs/2026-12-24-foreshadow-design.md), and task order in the
[build plan](superpowers/plans/2026-12-24-foreshadow-linux-recorder.md).

## 1. Overview

```
 GNOME compositor (AMD GPU)
        │ screen frames, shared memory
        ▼
 ┌─ PipeWire thread ─┐     ┌─ Encoder thread ──────────────────────────┐
 │ copy pixels       │     │ tick 60/s ─> Pacer ─> Encoder ─> append   │
 │ mailbox.put() ────┼──┐  │     ▲                (NVENC)        │     │
 └───────────────────┘  │  └─────┼───────────────────────────────┼─────┘
                        ▼        │                               ▼
                  ┌─ FrameMailbox ─┐                    ┌─ SegmentRing ──────┐
                  │ 1 newest frame │                    │ ~300 files of 2 s  │
                  └────────────────┘                    └─────────┬──────────┘
                                                                  │ snapshot()
 `foreshadow save` ──socket──> control thread ──> Recorder ──> save thread ──> clip.mp4
```

Two things run independently: recording never stops, and saving reads a frozen view of what was recorded.

## 2. Process start

`foreshadow run`, in order. Each step must succeed before the next.

| # | Step | On failure |
|---|---|---|
| 1 | Block `SIGINT` and `SIGTERM` in `main`, before any thread exists, so all threads inherit the mask | Exit 1 |
| 2 | Resolve paths from the XDG variables | Exit 1 |
| 3 | Bind the control socket. If it exists, try connecting: an answer means another copy is running; a refusal means it is stale, so unlink and bind | Exit 1: `ForeShadow is already running` |
| 4 | Create the segment folder (`0700`) and delete leftover `*.seg` files | Exit 1 |
| 5 | Start the portal thread and open a screen-cast session | Exit 1, for example if permission is denied |
| 6 | Connect PipeWire and negotiate a format | Exit 1 |
| 7 | Start the encoder and save threads | Exit 1 |
| 8 | First frame arrives: open NVENC at its size | State `Failed`, with the reason in `status` |
| 9 | Main thread waits in `sigwait` or for a `quit` request | |

The socket comes before the segment folder on purpose. Otherwise a second copy would delete the first copy's
live segments before noticing it was running.

The encoder opens on the first frame because the size and pixel format are unknown until then.

## 3. Threads

| Thread | Owns | Blocks on | Must never |
|---|---|---|---|
| Main | Startup, shutdown | `sigwait` | Do recording work |
| Portal | A private `GMainContext`, the portal session | GLib loop | Join itself or stop capture |
| PipeWire | `pw_thread_loop`, the stream | PipeWire events | Encode, touch disk, wait |
| Encoder | `Encoder`, `Pacer`, last frame | Tick deadline | Wait for a save |
| Save | One clip at a time | Job queue | Hold the ring lock while reading files |
| Control | Socket; one short-lived thread per client, 4 at most | `accept`, `read` | Touch the ring directly |

- **Portal thread:** libportal calls are asynchronous and need a running GLib loop. A private thread lets
  `PortalSession::open()` look like an ordinary blocking call *(verify that signals arrive on the private context)*.
- **Client threads:** `save` replies only when the clip is finished. A thread per client lets that wait happen
  without delaying `status`. A client that sends nothing for 1 second is disconnected.

### Shared state

| Data | Written by | Read by | Protection |
|---|---|---|---|
| Newest frame | PipeWire | Encoder | Mailbox mutex, held for a pointer swap |
| Segment list | Encoder | Save, control | Ring mutex |
| State and reason | Any | Control, encoder | Recorder mutex |
| Stream info | Encoder | Save | Recorder mutex, copied with the snapshot |

**Lock order:** Recorder, then ring. The mailbox lock is never held together with another.

## 4. Getting the screen

Wayland does not let programs read the screen directly. The user has to grant access through the desktop portal.

```
xdp_portal_create_screencast_session   one monitor, cursor embedded, PERSISTENT, saved token
xdp_session_start                      GNOME shows its dialog, or skips it if the token is valid
xdp_session_get_restore_token          save it (0600); tokens can change, so save after every start
xdp_session_get_streams                node id
xdp_session_open_pipewire_remote       file descriptor
        ▼
pw_context_connect_fd                  PipeWire takes ownership of the descriptor
pw_stream_connect                      INPUT, node id, AUTOCONNECT | MAP_BUFFERS
```

Format offered: BGRx, BGRA, RGBx or RGBA; any size; variable rate with `maxFramerate` 60/1. Buffer types
offered: `MemFd` and `MemPtr` only, so the compositor delivers mapped memory instead of GPU handles.

**For each callback:**

1. Dequeue every waiting buffer. Keep the newest and requeue the rest.
2. Skip it if the chunk is empty or marked corrupted.
3. Copy `height` rows from `data + chunk->offset`, stepping by `chunk->stride`. Stride can exceed `width * 4`.
4. Requeue the buffer. Keeping it would starve the compositor.
5. `mailbox.put(frame)`.

Pixels are copied because the buffer belongs to the compositor and is reused immediately. One frame is
1920 x 1080 x 4 = 8.3 MB, or about 498 MB/s at 60 fps. This copy is the main CPU cost. Frame buffers should be
reused, since allocating and clearing 8.3 MB sixty times a second is avoidable work.

## 5. Mailbox and pacing

The mailbox holds one frame. If a second arrives before the first is taken, it replaces it and `dropped` goes
up by one. This limits memory and always favours the most recent picture.

The encoder thread wakes every 1/60 s:

```
deadline += 1/60 s; sleep_until(deadline)
if now is past the next deadline: deadline = now        # never catch up in a burst
frame = mailbox.take()
if frame: last = frame
if last and pacer.should_encode(now, frame != null):
    key = ring.needs_keyframe(now)
    for packet in encoder.encode(last, pts = now, key):
        ring.append(packet)
```

A still screen sends no frames. The pacer therefore repeats the last frame once a second, which keeps time
moving in the clip and lets old segments expire. These repeats cost almost nothing to store.

## 6. Encoding

| `h264_nvenc` setting | Value | Why |
|---|---|---|
| `time_base` | 1/90000 | One 60 fps frame is exactly 1500 units; also the MP4 timescale |
| `framerate` | 60/1 | Rate control budget |
| `rc`, `bit_rate`, `rc_max_rate` | `vbr`, 15 Mbps, 25 Mbps | Quality with a size limit |
| `profile` | `high` | Plays widely |
| `max_b_frames` | 0 | Output order equals input order, so `dts = pts` |
| `forced-idr` | 1 | Forced keyframes become real cut points |
| `gop_size` | 600 | Safety net only; the ring asks for keyframes |
| `rc-lookahead` | 0 | No held-back frames |
| `delay` | 0 | FFmpeg's default lets NVENC hold packets back, so a save would miss the latest frames |
| `AV_CODEC_FLAG_GLOBAL_HEADER` | on | Puts SPS/PPS in `extradata`, which MP4 needs |

NVENC accepts the 4-byte RGB formats directly, so there is no colour conversion on the CPU. FFmpeg uploads each frame
to the NVIDIA GPU.

**IDR frames.** Most frames store only differences from earlier ones. An IDR frame is complete by itself and
stops later frames from referring to anything before it. It is the only safe place to start a clip.

**Time.** Timestamps come from `steady_clock`, not a frame counter, so dropped frames never make video play
too fast. On Linux this clock stops during suspend, so sleeping leaves no gap in a clip.

## 7. The 10-minute sliding window

### Segment file

A segment is a run of records with no file header. Numbers are little-endian.

```
offset  size  field
0       8     pts_ns   int64
8       4     flags    uint32   bit 0 = keyframe
12      4     size     uint32   bytes of H.264 that follow
16      size  data     H.264 Annex B
```

A crash can leave only the final record incomplete. The reader checks the remaining length before each read
and stops there. Files are named by an increasing number, such as `00000042.seg`. There is no `fsync`, because
the buffer is discarded after a crash anyway.

### Appending

```
append(packet):
    if packet.keyframe and (no current segment or packet.pts - current.first_pts >= 2 s):
        close the current file and open the next
    else if no current segment:
        return                                  # nothing can decode this packet
    write the record; current.last_pts = packet.pts
    while front is not current and front.last_pts <= packet.pts - 600 s:
        pop front
```

`needs_keyframe(pts)` uses the same 2-second rule, so the encoder produces a keyframe exactly when the ring
wants to split.

### How it slides

```
now = 600 s   [0-2][2-4][4-6] ........ [596-598][598-600]     300 files
now = 602 s        [2-4][4-6] ........ [598-600][600-602]     first file deleted
now = 604 s             [4-6] ........ [600-602][602-604]     next file deleted
```

Whole segments are removed, so a full buffer holds 10 minutes, give or take about 2 seconds. Expiry compares the segment's *last* packet
with the newest one. After a pause longer than 10 minutes, everything old therefore goes at once instead of leaving
a clip with hours of frozen picture.

### Size

| Item | At 15 Mbps average | At 25 Mbps peak |
|---|---|---|
| One segment | 3.75 MB | 6.25 MB |
| Full buffer | 1.13 GB | 1.88 GB |
| Written per hour | 6.75 GB | 11.25 GB |

Record headers add at most 36,000 x 16 bytes, about 0.6 MB.

### Lifetime

The ring holds a `shared_ptr` to each segment, and so does every snapshot. The `Segment` destructor deletes the file.

```
ring drops segment 42 ── save still holds it ──> file stays
save finishes ────────── last owner gone ──────> file deleted
```

Saving therefore needs no "in use" flags and cannot race with cleanup. During a slow save, disk use briefly exceeds the normal buffer size.

## 8. Saving a clip

```
client      control thread         Recorder              save thread
  │ "save\n"     │                    │                       │
  ├─────────────>│ save() ───────────>│ snapshot + StreamInfo │
  │              │                    ├── job ───────────────>│ write .part, rename
  │              │ waits on future    │                       │
  │ "ok <path>"  │<───────────────────────────── result ──────┤
```

1. **Snapshot at request time.** Under the locks, flush the current file, copy the list of `shared_ptr`s and
   record how many bytes of the open segment are readable. This is quick and copies no video. A save queued behind another still
   covers the moment its key was pressed.
2. **Check space.** Refuse if the snapshot would not fit on the clip drive.
3. **Open** `<name>.mp4.part` with the `mp4` muxer named explicitly, and pass it `extradata`.
4. **Copy packets.** Subtract the first timestamp, set `dts = pts`, and rescale to the stream's time base. The muxer may change
   that base when the header is written, so read it afterwards. Each packet's duration is the gap to the next one; the last gets 1/60 s.
5. **Finish.** Write the trailer, close, and rename to `.mp4`. A visible `.mp4` is therefore always complete.

On any error, delete the `.part` file and return the reason. Recording is unaffected. Because video is only copied, the
cost is mostly reading and writing about 1.1 GB.

## 9. States

```
            start                    pause / stop sharing / low disk
 (starting) ─────> Recording ───────────────────────────────────────> Paused
                     │   ▲                                              │
     encoder failure │   └────────────────── resume ────────────────────┘
                     ▼
                   Failed      reason shown by `status`; restart needed
```

| Event | Encoder | Buffer | Capture |
|---|---|---|---|
| `pause` | Kept open, idle repeats stop | Kept, can still be saved | Portal session closed |
| `resume` | Reused if size and format match | Kept, unless the gap exceeds the window | New session using the saved token |
| "Stop sharing" | As `pause` | As `pause` | Never reopened automatically |
| Under 5 GB free | As `pause` | As `pause` | As `pause`; checked at each new segment |
| Size or format change | Closed and reopened | Cleared, because one MP4 track needs one `StreamInfo` | Unchanged |

The capture-stopped callback runs on the portal or PipeWire thread, so it only records the new state. Cleanup
happens in `resume()` or `stop()` on another thread; a thread that tried to join itself would deadlock.

A paused or idle GNOME indicator should match what ForeShadow is doing, which is why `pause` closes the session.
What GNOME does to the session on screen lock is unknown *(verify in Task 7)*.

## 10. Shutdown

`SIGINT`, `SIGTERM` and `foreshadow quit` follow the same path, from producer to consumer:

1. Stop accepting commands.
2. Stop capture and close the portal session.
3. Stop and join the encoder thread.
4. Let queued saves finish, then join the save thread.
5. Reply to waiting clients and join their threads.
6. Clear the ring, which deletes the segment files.
7. Remove the socket.

After a crash or `SIGKILL`, segments stay on disk until the next start removes them.

## 11. Resource limits

| Resource | Limited by |
|---|---|
| Raw frames in memory | A few at 8.3 MB each: one being copied, one in the mailbox, one last frame, plus encoder surfaces |
| Encoded video in memory | One packet at a time, plus file buffers |
| Disk | The window, the peak bitrate and the 5 GB free-space floor |
| Encode rate | 60 per second, although the display runs at 300 Hz |
| Clients | 4 |

The system's page cache may hold recent segments in RAM. That memory is reclaimed when other programs need it.

**Cost still to be measured:** the desktop is drawn on the AMD GPU and encoded on the NVIDIA one, so each
frame goes AMD → system memory → NVIDIA. Plan Task 5 decides whether that is acceptable.

## 12. Moving to Windows

| Unchanged | Replaced |
|---|---|
| Mailbox, pacer, segment ring, clip writer, recorder | Portal and PipeWire → Windows Graphics Capture |
| Encoder settings | Frame upload → D3D11 textures |
| Command names and replies | Unix socket → named pipe; GNOME shortcut → global hotkey |

Two Linux assumptions need attention: Windows cannot normally delete a file that is still open, so readers must close
segments before releasing them, and `steady_clock` may keep counting during sleep there, leaving a gap in the clip.
