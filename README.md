# PTs — Pro Theatre Show

> **Next-Generation Show-Safe Audio Playback & Live Show Control for Windows**  
> **Current Release:** `v1.5.0 [Lyrebird]` • **Platform:** Windows 10/11 (x64) + Android Remote • **License:** [`LICENSE`](LICENSE)

🇬🇧 **English** | [🇷🇺 Русский](README_RU.md)

[![Latest Release](https://img.shields.io/github/v/release/KoshkuPoteryali/PTShowSS?color=ff8c00&label=Release&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/KoshkuPoteryali/PTShowSS/total?color=00d2ff&label=Downloads&style=flat-square)](https://github.com/KoshkuPoteryali/PTShowSS/releases)
[![Online Manual](https://img.shields.io/badge/Docs-Interactive%20Manual%20v1.5-2ea44f?style=flat-square)](https://koshkupoteryali.github.io/PTShowSS/)
[![Telegram](https://img.shields.io/badge/Telegram-@PTSHOWSS-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/PTSHOWSS)
[![Boosty](https://img.shields.io/badge/Support-Boosty-f15f2c?style=flat-square)](https://boosty.to/ptshowss)
[![Lava.top](https://img.shields.io/badge/Support-Lava.top-ff8c00?style=flat-square)](https://app.lava.top/protheatreshow)

---

**PTs (Pro Theatre Show)** is a lightweight, rock-solid live audio playback and show control engine built for theatrical performances, concerts, and sound designers who want QLab-grade speed and automation on Windows — with **zero audio dropouts** under live stage load. Currently distributed for free.

![PTs 1.5 Main Interface](docs/screenshots/main.png)

---

## 🎯 Why PTs on Windows?

| Capability | What It Gives You on Stage |
|---|---|
| **Native C++ / JUCE Engine** | Instant response, compact footprint (~14 MB portable), no subscription, no macOS lock-in. |
| **Show-Safe Lock-Free Playback** | Active-Only routing, two-pass RAM preloading (`[RAM Full]` / `[RAM Head]` / `[Stream]`), MediaFoundation decoding, Anti-Idle Keep-Alive. |
| **Sidechain Ducking & DSP** | Built-in **`Sidechain TO`** auto-ducking, per-bus **EQ / Compressor / Peak Limiter**, per-cue **FX Rack**, `Signalsmith Stretch`, and click-free **`Stop Tail`** (`Reverb`, `Delay`, `Tape Down`). |
| **Cart Machine & Cue Versions** | Dockable **`8×10` Cart Machine** (`Ctrl+T`) + non-destructive **Cue Versions** with **REAPER (`.rpp`)** and **Audacity / Wave Editor** auto-reload. |
| **Full Booth Automation** | **Yamaha RCP (`QL5 / CL / TF5`)**, **MIDI (`Normal / Toggle / Fade`)**, **OSC / X32**, **Macros Cue**, **Cue Points Golden Set**, **MTC / LTC**, and **SyncLink 2.0 Hot Standby**. |
| **WebRemote 2.0 & Android App** | Unified mobile Operator console + Read-Only Monitor for lighting/stage managers + standalone **`PTs_Remote.apk`** with Wi-Fi auto-discovery. |
| **Stage Safety & Diagnostics** | **FedorWall (`Ctrl+G`)** show lock, **Focus Loss Alert**, **Audio Device Loss Recovery**, built-in **Debug Console (`Ctrl+\`` / `--console`)**, and Shift Log. |

---

## ✨ Key Highlights in v1.5.0 [Lyrebird]

### 🦆 Sidechain Ducking & Studio Audio Engine
* **`Sidechain TO` Ducking:** Automatically duck background music or entire cue groups whenever a narration/effect cue plays — with configurable dB attenuation, Attack/Release, and curves.
* **Lock-Free Streaming & Two-Pass RAM Preloader:** Glitch-free start even from slow HDDs, zero CPU on idle cues, per-cue **`Manual Fade`** independent from natural `Fade Out`, Project Media Auto-Import (`AudioFiles/`), and `[IP]` (In Project) file manager badges.
* **Signalsmith Stretch & `ShowTailEngine`:** Clean pitch/tempo shifting and seamless 12 ms AC-crossfaded `Stop Tail` (`Reverb`, `Delay`, `Tape Down`).

### 🎛️ Cart Machine & Non-Destructive Cue Versions
* **Dockable Cart Machine (`Ctrl+T`):** Instant trigger pad grid (`1×1` to `8×10`) with custom colors, hotkeys, repeat options, and drag-and-drop — completely independent from the main cue stack.
* **REAPER & Audacity / Wave Editor Integration:** Keeps originals isolated as `_v1` inside `versions/<cue>/`, launches `.rpp` projects or fresh `_v{N+1}` working copies, and automatically switches idle unlocked cues on export with full `Ctrl+Z` Undo.

### 🎚️ Yamaha RCP, Macros Cue & Expanded Show Control
* **Yamaha RCP (`QL5 / CL / TF5`):** Built-in command catalogs, inline inspector editor, `Normal / Toggle / Fade` modes, and non-blocking TCP client (`49280` / `50003`).
* **Macros Cue:** Dispatch keystrokes to background Windows apps without stealing focus from PTs, including `Toggle` mode.
* **Cue Points "Golden Set" & `Set Toggle State`:** 10 timeline actions (`Play / Stop / Fade / Pause / Resume / Select Target Cue`, `Pause Self`, `Fade All`, `Stop All`, `Stage Prompt HUD`) plus silent or active Toggle state control from Control Cues.
* **Smart Playlist UX:** Dual-state Group Drag-and-Drop indicator (`Root` vs `↳ Group`), `Alt+Drag` Control Cue linking, `Clear All Tags`, and smart custom Cue ID renumbering.

### 📱 WebRemote 2.0, `PTs_Remote.apk` & SyncLink 2.0
* **WebRemote 2.0:** Unified Operator `Show + Playlist` screen, instant single-tap transport, smooth zero-lag Master Volume sync, `Cart` tab, and PIN-free Read-Only `Monitor` for lighting designers and stage managers.
* **`PTs_Remote.apk` (Android Companion):** Saved Device Hub with live `ONLINE/OFFLINE` ping, QR-Remote scanner, automatic LAN discovery (`UDP 48080`), 1-tap PC switching, and Android 15 edge-to-edge support.
* **SyncLink 2.0 & Debug Console (`Ctrl+\`` / `--console`):** Master/Standby redundancy with show hash verification, plus a built-in engineering CLI (`status`, `cue info`, `diag dump`) that respects `FedorWall`.

---

## 📸 Interface Tour (v1.5 Lyrebird)

| Project Hub | Sidechain Ducking (`Sidechain TO`) |
| :---: | :---: |
| ![Project Hub](docs/screenshots/hub.png) | ![Sidechain Ducking](docs/screenshots/sidechain.png) |
| **Dockable Cart Machine** | **Yamaha RCP & Macros Cue** |
| ![Cart Machine](docs/screenshots/cartmachine.png) | ![Yamaha RCP and Macros](docs/screenshots/rcp-macros.png) |
| **WebRemote 2.0 & Android App** | **Built-In Debug Console** |
| ![WebRemote & Android](docs/screenshots/webremote-android.png) | ![Debug Console](docs/screenshots/debug-console.png) |
| **Audio & Output Matrix** | **Bus & Cue DSP Rack** |
| ![Audio Matrix](docs/screenshots/tab-audio.png) | ![DSP Rack](docs/screenshots/tab-dsp.png) |

---

## ⚡ Quick Start & System Requirements

* **OS:** Windows 10 / 11 (64-bit) • **Companion App:** Android 8.0+
* **Audio Drivers:** `WASAPI`, `ASIO`, `DirectSound`
* **Formats:** `WAV`, `AIFF`, `FLAC`, `OGG`, `MP3`, `M4A`, `WMA` + audio extraction from `MP4`, `MOV`, `AVI`, `MKV`, `WMV`
* **Control Protocols:** `MIDI`, `OSC`, `Yamaha RCP (TCP)`, `MTC`, `LTC`, `WebRemote (HTTP)`, `SyncLink (UDP)`

**3-Step Quick Start:**
1. Download **`PTs_Setup_1.5.0_Lyrebird.exe`** (installer + offline v1.5 manual + VC++ Redist) or **`PTs_1.5.0_Lyrebird.exe`** (portable) from [**Latest Release**](https://github.com/KoshkuPoteryali/PTShowSS/releases/latest) — plus optional **`PTs_Remote_1.0.1.apk`** for Android.
2. Configure your audio interface & output buses in **Setup → Audio & Matrix Setup**.
3. Drop audio files into the Cue List, arm **FedorWall (`Ctrl+G`)** before curtain, and press **`Enter` / `Space`** (`GO`) to run the show!

> [!NOTE]
> Because the binaries do not currently have a commercial EV code-signing certificate, Windows SmartScreen may show a prompt on first launch (*More info → Run anyway*).

---

## 📖 Documentation, Community & Support

* 🌐 [**Online Interactive Manual v1.5 (EN / RU)**](https://koshkupoteryali.github.io/PTShowSS/) — 24 chapters + network ports & limits reference.
* 💻 [**Debug Console & CLI Guide (RU)**](docs/Debug_Console_Guide_RU.md) — engineering terminal commands & diagnostics.
* 🎚️ [**Yamaha QL5 / CL RCP Command Reference (RU)**](docs/Yamaha_QL5_RCP_Commands_ru.md) — full protocol cheat sheet.
* 📋 [**Full Changelog**](CHANGELOG.md) — complete version history from `v1.0.0` to `v1.5.0 [Lyrebird]`.
* 💬 [**Telegram Channel (@PTSHOWSS)**](https://t.me/PTSHOWSS) & [**GitHub Discussions**](https://github.com/KoshkuPoteryali/PTShowSS/discussions)
* ❤️ **Support Development:** [**Boosty**](https://boosty.to/ptshowss) • [**Lava.top**](https://app.lava.top/protheatreshow)
* 🐛 [**Report a Bug / Request a Feature**](https://github.com/KoshkuPoteryali/PTShowSS/issues/new/choose)
