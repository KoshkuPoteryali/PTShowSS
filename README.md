# PTs — Pro Theater Show

> **Next-Generation Show-Safe Audio Playback & Live Show Control for Windows**  
> **Current Release:** `v1.4 [Owl]` • **Platform:** Windows 10/11 (x64) • **License:** [`LICENSE`](LICENSE)

🇬🇧 **English** | [🇷🇺 Русский](README_RU.md)

[![Latest Release](https://img.shields.io/github/v/release/KoshkuPoteryali/PTShowSS?color=ff8c00&label=Release&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/KoshkuPoteryali/PTShowSS/total?color=00d2ff&label=Downloads&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/releases)
[![Online Manual](https://img.shields.io/badge/Docs-Interactive%20Manual%20v1.4-2ea44f?style=flat-square)](https://koshkupoteryali.github.io/PTShowSS/)
[![Discussions](https://img.shields.io/github/discussions/KoshkuPoteryali/PTShowSS?color=8957e5&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/discussions)

---

**PTs (Pro Theater Show)** is a lightweight, high-reliability live audio playback and show control system built for theatrical performances, live events, and sound designers who need QLab-grade speed and ergonomics on Windows — with **zero audio dropouts** under stage load.

![PTs Main Interface](docs/screenshots/main.png)

---

## 🎯 Why PTs on Windows?

| Capability | What It Gives You on Stage |
|---|---|
| **Native C++ / JUCE Engine** | Instant response, tiny footprint (~11 MB portable), zero subscription, no macOS lock-in. |
| **Show-Safe Lock-Free Playback** | Idle cues cost zero CPU; two-pass RAM preloading + MediaFoundation streaming eliminate micro-stutters. |
| **Built-In Bus & Cue DSP** | Per-output-bus **EQ, Compressor, Peak Limiter** + per-cue **FX Rack** & `Signalsmith Stretch`. |
| **Artistic `Stop Tail` Engine** | Seamless **Reverb**, **Delay**, and real-time **Tape Down** deceleration on cue stop without clicks. |
| **Stage Safety First** | **FedorWall (`Ctrl+G`)** locks show edits & window close; **Focus Loss Alert** warns if hotkeys lose OS focus. |
| **Script & Tablet Control** | Built-in **Script Editor** with auto-scroll (`[Q#ID]`), **Web Remote** for tablets, **MIDI/OSC**, and **MTC/LTC**. |

---

## ✨ Key Highlights in v1.4 [Owl]

### 🛡️ Show-Safe Lock-Free Audio Engine
* **Active-Only Routing:** Idle cues are completely bypassed on the real-time audio thread, eliminating unnecessary buffer copies in 300+ cue shows.
* **Glitch-Free Streaming & Two-Pass RAM Preloader:** Instant start (`[RAM Head]`) with background full-track caching (`[RAM Full]`) and lock-free streaming (`[Stream]`).
* **Fast Project Loading (~200 ms for 300 cues)** & **Zero-Cost Idle** UI timers.
* **Audio Device Loss Protection:** If an audio interface disconnects mid-show, `AudioDeviceLostDialog` lets you reconnect safely without crashing the performance.

### 🚀 Signalsmith Stretch & `ShowTailEngine`
* **Studio-Grade Time Stretch & Pitch Shift:** Powered by `Signalsmith Stretch` for clean vocal and music processing without metallic phase artifacts.
* **Seamless `Stop Tail` (`Reverb`, `Delay`, `Tape Down`):** Lock-free tail engine with a **12 ms AC crossfade ring buffer** eliminating clicks on cue stop or waveform seek.

### 🎧 Output Matrix & Bus DSP Rack
* **Flexible `Audio & Matrix Setup`:** Arbitrary N-channel output grouping (`Mono`, `Stereo`, `Quad`, custom buses) with dedicated **PFL (Pre-Fader Listen)** routing.
* **Per-Bus DSP Rack:** Built-in **EQ, Compressor, and Peak Limiter** with real-time metering on every output bus, plus per-cue modular `fxRack` with global presets.

### 🎵 Next-Gen Playlist Cues
* Multi-track ambient/foyer loops inside a single cue with **Shuffle**, **Crossfade**, and background pre-staging for zero-dropout transitions.
* Live active track display (`Cue > [Track]`), waveform preview, and HUD progress indicator.

### 🎹 MIDI, OSC & `StopSend` / `FadeSend`
* **MIDI Cues (`Normal`, `Toggle`, `Fade`):** Dedicated asynchronous `SenderThread` with message coalescing and 2 ms hardware-safe pacing to prevent USB-MIDI adapter buffer overflows.
* **OSC & Web Remote:** Built-in Web Remote server for tablet/phone control and full OSC command routing.
* **Timecode Sync:** **MTC** and **LTC (Audio)** support for redundant/backup show rigs.
* **`StopSend` / `FadeSend` Matrix:** Fine-grained control over external MIDI/OSC targets on `Stop All` and `Panic Fade`.

### 🔒 Operator Workflow & Reliability
* **Integrated Script Editor & Notes Sidebar:** Drag cues into the play script (`[Q#ID]`), auto-scroll during playback, and highlight lines with a 6-color marker.
* **Smart `Auto-Heal` & `Export Bundle`:** Automatically relocates moved audio files and packages entire shows with SHA-verified integrity.
* **`Alt+Drag` Control Cue Linking:** Link control cues visually in the playlist with a dedicated `Targets` column.

---

## 📸 Interface Tour

| Project Hub | Cue Inspector |
| :---: | :---: |
| ![Project Hub](docs/screenshots/hub.png) | ![Cue Inspector](docs/screenshots/inspector.png) |
| **Audio & Output Matrix** | **Bus & Cue DSP Rack** |
| ![Audio Matrix](docs/screenshots/tab-audio.png) | ![DSP Rack](docs/screenshots/tab-dsp.png) |
| **Triggers, MIDI & OSC** | **Markers & Automations** |
| ![Triggers](docs/screenshots/tab-triggers.png) | ![Markers](docs/screenshots/tab-markers.png) |
| **Script Editor & Capture** | **File Manager & Auto-Heal** |
| ![Script Editor](docs/screenshots/script.png) | ![File Manager](docs/screenshots/files.png) |

---

## ⚡ Quick Start & System Requirements

* **OS:** Windows 10 / 11 (64-bit)
* **Audio Drivers:** `WASAPI`, `ASIO`, `DirectSound`
* **Audio Formats:** `WAV`, `FLAC`, `OGG`, `MP3`, `AAC`, `WMA` (via Windows MediaFoundation)
* **Control Protocols:** `MIDI`, `OSC`, `MTC`, `LTC (Audio)`, `Web Remote (HTTP)`

**3-Step Quick Start:**
1. Download **`PTs_Setup_v1.4.exe`** (installer + offline manual + VC++ Redist) or **`PTs_1.4.0.exe`** (portable) from [**Latest Release**](https://github.com/KoshkuPoteryali/PTShowSS/releases/latest).
2. Configure your audio interface & output buses in **Setup → Audio & Matrix Setup**.
3. Drag audio files into the Cue List, adjust Fade/Tail/Routing in the Inspector, and press **`Enter` / `Space`** (`GO`) to run your show!

> [!NOTE]
> Because the binaries do not currently have a commercial EV code-signing certificate, Windows SmartScreen may show a prompt on first launch (*More info → Run anyway*).

---

## 📖 Documentation & Community

* 🌐 [**Online Interactive Manual v1.4 (EN / RU)**](https://koshkupoteryali.github.io/PTShowSS/) — 21 chapters covering Quick Start, Audio Matrix, DSP, MIDI/OSC, Timecode, Web Remote, Shortcuts, and Troubleshooting.
* 📋 [**Full Changelog**](CHANGELOG.md) — detailed version history from `v1.0.0` to `v1.4 [Owl]`.
* 💬 [**GitHub Discussions**](https://github.com/KoshkuPoteryali/PTShowSS/discussions) — questions, show workflows, and ideas.
* 🐛 [**Report a Bug / Request a Feature**](https://github.com/KoshkuPoteryali/PTShowSS/issues/new/choose)