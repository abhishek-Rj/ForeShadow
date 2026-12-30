# ForeShadow Design

**Implementation plan:** [Linux recorder](../plans/2026-12-24-foreshadow-linux-recorder.md) · **Internals:** [architecture](../../architecture.md)

## 1. Goal

Save something that already happened on screen. Run in the background, keep the last 10 minutes, and
produce an MP4 when asked.

**Decided by the user:** C++ with PipeWire and FFmpeg (to learn while building); video only; this Linux
machine first, then Windows as the main target.

**Not in the first version:** audio, GUI, editing, multiple monitors, other Linux desktops, uploads.

**It has failed if** games stutter, memory or disk use keeps growing, or it records without the user knowing.

## 2. Approaches considered

| Approach | Verdict |
|---|---|
| Store GPU instructions and replay them | Rejected. Also needs all textures, buffers, shaders and a GPU state snapshot; hooks into every game (slow, anti-cheat risk); huge data |
| Store raw frames | Rejected. 1080p60 is about 500 MB/s, or 300 GB for 10 minutes |
| **Store hardware-compressed video** | **Chosen.** About 1.1 GB for 10 minutes, using the GPU's separate encoder chip |

For building it, Rust + GStreamer and wrapping OBS were offered. The user chose C++ + PipeWire + FFmpeg for
control and learning, accepting more low-level work.

## 3. Architecture

```
┌─ PLATFORM (Linux now, Windows later) ─┐
│ Portal ──permission──> PipeWire       │
│                        capture        │
└───────────────────────────┬───────────┘
                            │ Frame (raw pixels)
┌─ CORE (shared) ───────────▼───────────────────────────────────────┐
│ FrameMailbox ──> Pacer ──> Encoder ──> SegmentRing ──> ClipWriter │
│ newest frame     60 fps    NVENC       2 s files       .mp4       │
│ only             max       H.264       last 10 min                │
└───────────────────────────────────────────▲───────────────────────┘
                                            │ save / pause / resume / status / quit
┌─ PLATFORM ────────────────────────────────┴───────────┐
│ Unix socket <── `foreshadow save` <── GNOME shortcut  │
└───────────────────────────────────────────────────────┘
```

**Boundary rule:** nothing in `src/core` includes PipeWire, GLib or Unix-only headers.

### Parts

| Part | Job | Knows nothing about |
|---|---|---|
| `CaptureSource` | Deliver frames from the screen | Encoding, storage |
| `FrameMailbox` | Hold only the newest frame | What frames contain |
| `Pacer` | Decide when a frame is encoded | Threads, FFmpeg |
| `Encoder` | Turn frames into H.264 packets | Files, time window |
| `SegmentRing` | Store packets, delete old ones | MP4, FFmpeg |
| `ClipWriter` | Join segments into an MP4 | Capture, live recording |
| `Recorder` | Connect the parts and own the encoding thread | Platform details |
| `ControlServer` | Receive commands | How recording works |

### Threads

| Thread | Work | Must never |
|---|---|---|
| PipeWire | Copy a frame into the mailbox | Encode, touch disk, wait |
| Encoder | Pace, encode, append to the ring | Wait for a save |
| Save | Write the MP4 | Hold the ring's lock while copying |
| Portal | Screen permission and session events | Stop capture itself |
| Control | Commands, one short-lived thread per client | Touch the ring directly |
| Main | Start up, wait for a stop signal, shut down | Do recording work |

If encoding falls behind, the mailbox overwrites the old frame. Frames drop; memory does not grow.

## 4. How it behaves

**Recording.** The encoder thread ticks 60 times a second and encodes if a new frame has arrived. PipeWire
sends nothing when the screen is still, so after 1 second without a change the last frame is encoded again.

**Segments.** Video can only be cut at a keyframe. Each segment therefore starts with one and lasts about
2 seconds. A segment is deleted once its last packet is more than 10 minutes older than the newest.

```
segment file:  [pts_ns i64][flags u32][size u32][H.264 bytes]  repeated, little-endian
flags:         bit 0 = keyframe
```

**Saving.** Take a snapshot of the segment list, copy its packets to `<name>.mp4.part`, shift time to start at zero, then
rename to `.mp4`. Nothing is re-encoded. Recording continues. A segment's file is deleted only when its last
`shared_ptr` goes away, so a save cannot lose data to cleanup.

**Commands**

| Command | Result |
|---|---|
| `foreshadow run` | Ask for the screen, start recording |
| `foreshadow save` | Print the path of the finished clip |
| `foreshadow pause` / `resume` | Stop or restart capture; a pause appears as a frozen picture |
| `foreshadow status` | State, seconds buffered, disk used, frames dropped |
| `foreshadow quit` | Stop and delete the buffer |

**When things go wrong**

| Situation | Behaviour |
|---|---|
| Save before anything is recorded | Error: `nothing recorded yet` |
| NVENC unavailable | Stop with a clear error; never fall back to CPU encoding |
| Under 5 GB free | Pause and report it; saving is refused if the clip would not fit |
| Save fails midway | Delete the `.part` file, keep recording |
| User clicks GNOME's "stop sharing" | Pause; never reconnect until `resume` |
| Resolution changes | Start a new encoder and an empty buffer |
| Already running | The second copy refuses to start |
| Previous crash | Delete leftover segments and stale socket at startup |

## 5. Fixed values

| Setting | Value |
|---|---|
| Window / segment | 600 s / 2 s |
| Video | H.264 High, native resolution, 60 fps max, no B-frames |
| Bitrate | VBR, 15 Mbps average, 25 Mbps peak |
| Buffer | `$XDG_CACHE_HOME/foreshadow/segments`, mode `0700` (default `~/.cache`) |
| Clips | `~/Videos/ForeShadow/YYYY-MM-DD_HH-MM-SS.mp4`; adds `-2`, `-3` if taken |
| Permission token | `$XDG_STATE_HOME/foreshadow/restore-token`, mode `0600` (default `~/.local/state`) |
| Socket | `$XDG_RUNTIME_DIR/foreshadow.sock` |

The buffer is on disk because only about 7 of 15 GB RAM is free. `/tmp` is RAM on this machine, so it is not used.

## 6. Performance

Estimates until measured in Task 5.

| Measure | Target |
|---|---|
| CPU, whole machine | under 5% |
| Memory | under 300 MB |
| Game FPS loss | under 5% |
| Saving 10 minutes | under 5 s |
| Disk writes | about 7 GB per hour |

**Main risk: two GPUs.** AMD draws the desktop, but the encoder we will use is on NVIDIA, so every frame crosses
between them through normal memory. If targets are missed, first try DMA-BUF import, then AMD encoding.
Keep this work small, because it will not carry over to Windows. Keeping the NVIDIA GPU awake also uses battery.

## 7. Privacy

The buffer contains everything shown, including passwords. It stays on this computer, is readable only by
the user, can be paused, and is deleted on quit and at the next start after a crash.

## 8. Windows, later

| Part | Linux | Windows |
|---|---|---|
| Capture | Portal + PipeWire | Windows Graphics Capture |
| Frames | Normal memory | D3D11 textures passed straight to NVENC |
| Trigger | Socket + GNOME shortcut | Named pipe + global hotkey |
| Core | shared | shared |

`Frame` will need a GPU-texture variant. AMD and Intel encoders are needed before public release.
Protected video (such as Netflix) may record as black. Windows gets its own design and plan.

## 9. Left to the builder

Log wording, private helpers, and internal data structures, provided the interfaces and values above hold.
