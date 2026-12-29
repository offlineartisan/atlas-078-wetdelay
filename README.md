# atlas-078-wetdelay

**Twelve bit rack** · Recreate a 12-bit stereo delay rack.

![Atlas 078 Twelve bit rack CLAP editor with Clock, Skew, Regen and Blend controls](docs/screenshot.png)

[More in Delay and echo](https://github.com/offlineartisan/gedk-atlas#delay-and-echo) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [yonie/WetDelay](https://github.com/yonie/WetDelay) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 80s rack-style 24 kHz / 12-bit stereo delay

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-078-wetdelay/releases) page:

- **Linux (`x86_64`)**: `atlas-078-wetdelay-linux-x86_64.clap.tar.gz` — extract `atlas-078-wetdelay.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-078-wetdelay-macos-arm64.clap.tar.gz` — extract `atlas-078-wetdelay.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=78 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_078_wetdelay.so` to `atlas-078-wetdelay.clap`.
On macOS, package `target/release/libatlas_078_wetdelay.dylib` into `atlas-078-wetdelay.clap/Contents/MacOS/atlas-078-wetdelay`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
