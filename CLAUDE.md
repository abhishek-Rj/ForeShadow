# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

ForeShadow keeps the last 10 minutes of the screen as hardware-encoded video and writes an MP4 on demand.
C++20, FFmpeg (NVENC), PipeWire, libportal. It targets the owner's machine first (GNOME Wayland, AMD iGPU driving
the display, NVIDIA dGPU encoding). Windows is the eventual main target.

**Status: designed, not built.** `CMakeLists.txt` and `src/main.cpp` are empty. Update this line and the README's progress table as plan tasks land.

## Read before working

| Doc | Authority on |
|---|---|
| `docs/superpowers/specs/2026-12-24-foreshadow-design.md` | Behaviour, scope, fixed values (section 5) |
| `docs/architecture.md` | Runtime internals: startup, threads, data flow, file format, shutdown |
| `docs/superpowers/plans/2026-12-24-foreshadow-linux-recorder.md` | Task order, interfaces, required tests |

If code has to differ from a doc, change the doc in the same commit.

## Commands

These work once plan Task 1 has created the build.

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug       # configure
cmake --build build                                         # build
ctest --test-dir build --output-on-failure                  # all tests
./build/foreshadow_tests --gtest_filter='SegmentRing.*'     # one suite
./build/foreshadow_tests --gtest_filter='SegmentRing.ExpiresOldSegments'   # one test

# Thread sanitizer: required for changes to the recorder, mailbox or ring
cmake -S . -B build/tsan -G Ninja -DCMAKE_CXX_FLAGS=-fsanitize=thread
cmake --build build/tsan && ctest --test-dir build/tsan --output-on-failure

ffmpeg -v error -i clip.mp4 -f null -                       # valid clip prints nothing
```

Encoder tests need the NVIDIA GPU and skip without it. On this machine, a skipped encoder test is a failure.

## Architecture in brief

```
CaptureSource -> FrameMailbox -> Pacer -> Encoder -> SegmentRing -> ClipWriter
 (platform)      (1 frame)      (60 fps)  (NVENC)    (2 s files)    (MP4, no re-encode)
```

`src/core` is shared with the future Windows build. `src/platform/linux` holds everything OS-specific.
`Recorder` connects the parts and is the only one that knows them all.

## Do

- Keep the PipeWire callback to one copy and one mailbox `put`.
- Drop frames when encoding falls behind. Every queue has a fixed size.
- Start every segment with an IDR keyframe; clips can only begin there.
- Hold segments by `shared_ptr` while reading them. The last owner deletes the file.
- Wrap every FFmpeg, PipeWire and GLib handle in an RAII type.
- Use `steady_clock` nanoseconds for all video times.
- Teach as you build: explain a task's **Learn** topics before its code, then stop after the task so the owner
  can run it. Learning is a stated goal of this project.

## Don't

- Don't include PipeWire, GLib or Unix-only headers in `src/core`.
- Don't fall back to CPU encoding. Fail with a clear message.
- Don't re-encode when saving.
- Don't put the buffer in `/tmp`; it is RAM on this machine.
- Don't reconnect after the user clicks GNOME's "stop sharing". Wait for `resume`.
- Don't log, upload or copy screen content anywhere except the buffer and requested clips.
- Don't add audio, a GUI or multi-monitor support to the first version.
- Don't start DMA-BUF work until measurements from plan Task 5 show it is needed.

## Commits

A title, a blank line, then a description of what changed since the last commit and why.

```
feat: add rolling segment buffer

- Store encoded packets in 2-second segment files
- Delete segments once they leave the 10-minute window
- Keep files alive while a save is reading them
```

Title: `<type>: <what it does>`, imperative, lower case after the type, no full stop, 72 characters at most.

| Type | Use for |
|---|---|
| `feat` | New behaviour |
| `fix` | Bug fix |
| `upt` | Update to something existing, such as dependencies, settings or values |
| `improvement` | Existing behaviour made better |
| `perf` | Faster, or uses less memory, disk or GPU |
| `refactor` | Restructured code, same behaviour |
| `test` | Tests only |
| `docs` | Documentation only |
| `build` | CMake or compiler setup |
| `ci` | Automation pipelines |
| `chore` | Housekeeping that fits nowhere else |
| `revert` | Undo a commit; name its hash in the description |

- One logical change per commit. If two types fit, split it.
- Mark breaking changes with `!`, as in `feat!: change segment format`, and explain the break.
- Write the description from the staged diff, not from memory.
