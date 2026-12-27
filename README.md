# atlas-003-neuralnote

Deep-learning polyphonic audio-to-MIDI transcription plugin

## Background

Built from [DamRsn/NeuralNote](https://github.com/DamRsn/NeuralNote) (Apache-2.0) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-003-neuralnote/releases) page:

- **Linux (`x86_64`)**: `atlas-003-neuralnote-linux-x86_64.clap.tar.gz` — extract `atlas-003-neuralnote.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-003-neuralnote-macos-arm64.clap.tar.gz` — extract `atlas-003-neuralnote.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=3 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_003_neuralnote.so` to `atlas-003-neuralnote.clap`.
On macOS, package `target/release/libatlas_003_neuralnote.dylib` into `atlas-003-neuralnote.clap/Contents/MacOS/atlas-003-neuralnote`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
