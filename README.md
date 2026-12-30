# ForeShadow

Save the last 10 minutes of your screen, even if you forgot to hit record.

ForeShadow runs in the background and always holds the most recent 10 minutes of your screen. When something worth
keeping happens, one command turns it into an MP4.

> **Status: designed, not built yet.** There is nothing to install or run today. The design and build plan are
> finished, and coding starts with Task 1 below.

## How it will work

```
screen ──> PipeWire ──> NVIDIA encoder ──> 2-second pieces ──> keep the newest 10 minutes
                                                                        │ foreshadow save
                                                                        ▼
                                                                     clip.mp4
```

1. **Capture:** GNOME asks for permission, then PipeWire delivers screen frames.
2. **Compress:** the graphics card's dedicated video encoder turns them into H.264 at up to 60 fps.
3. **Slide:** video is stored in 2-second files. As new ones arrive, those older than 10 minutes are deleted.
4. **Save:** the stored pieces are joined into an MP4 without compressing them again, while recording continues.

It stores compressed video rather than the GPU's drawing instructions. Replaying instructions would also need every
texture, shader and buffer a game used, and would mean hooking into the game itself.

## Progress

| Task | Result | State |
|---|---|---|
| Design | Architecture and build plan | Done |
| 1 | Encode generated frames on the GPU | Next |
| 2 | Rolling buffer that deletes old video | Planned |
| 3 | Playable MP4 clips | Planned |
| 4 | Full recording pipeline, tested with fake frames | Planned |
| 5 | Real screen capture, with performance measured | Planned |
| 6 | `foreshadow save`: first usable version | Planned |
| 7 | Handling for low disk space, screen lock, suspend and long runs | Planned |
| Later | Windows, the main target | Needs its own plan |

## Planned commands

| Command | What it will do |
|---|---|
| `foreshadow run` | Start recording |
| `foreshadow save` | Save the last 10 minutes and print the file's path |
| `foreshadow pause` / `foreshadow resume` | Stop and restart capture |
| `foreshadow status` | Show state, buffered time, disk use and dropped frames |
| `foreshadow quit` | Stop and delete the buffer |

Clips will go to `~/Videos/ForeShadow/`. You will be able to bind `foreshadow save` to a GNOME keyboard shortcut.

## Expected cost

These are targets and estimates, not measurements. Task 5 will test them.

| Resource | Expected |
|---|---|
| CPU | Under 5% |
| Memory | Under 300 MB |
| Game frame rate | Under 5% loss |
| Disk space | About 1.1 GB, up to 1.9 GB in busy scenes |
| Disk writes | About 7 GB per hour |

## Requirements

The first version targets one setup: Linux, GNOME on Wayland, PipeWire, and an NVIDIA GPU with NVENC.

To build it you will need a C++20 compiler, CMake, Ninja, FFmpeg, libportal and GoogleTest. On Arch Linux, with the
NVIDIA driver already working:

```sh
sudo pacman -S --needed gcc cmake ninja pkgconf ffmpeg pipewire libportal gtest
```

## Building

This will work once Task 1 is done:

```sh
git clone https://github.com/abhishek-Rj/ForeShadow.git
cd ForeShadow
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

## Privacy

The buffer will contain everything your screen shows, including passwords and private messages. By design:

- Nothing leaves your computer.
- Only your user account can open the buffer folder.
- You can pause at any time.
- The buffer is deleted when you quit. After a crash, it is deleted at the next start.

## Not in the first version

Sound, a graphical interface, clip editing, multiple monitors, and AMD or Intel encoding.

## Documentation

- [Design](docs/superpowers/specs/2026-12-24-foreshadow-design.md): goals, behaviour and fixed values
- [Architecture](docs/architecture.md): how it works inside, from startup to a saved clip
- [Build plan](docs/superpowers/plans/2026-12-24-foreshadow-linux-recorder.md): the seven tasks in detail
- [CLAUDE.md](CLAUDE.md): project rules and commit convention

## License

No license has been chosen yet.
