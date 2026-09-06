# 🚀 PTShowSS 1.0 Release  — Full Changelog

A massive update transforming the application from an advanced audio player into a serious show control automation station, ready for live theatrical environments.

### ✨ New Features

* **OSC Timecode Generation (Timecode TX):** Added full support for outgoing timecode. The program can now act as the master clock for external lighting consoles and media servers.
* **Native ETC Eos Support:** Timecode OSC packets are automatically formatted to the ETC Eos lighting console family standard (`/eos/out/timecode`), allowing the use of the Learn function on the console without additional macros.
* **Scheduler Module:** Added a fully functional task scheduler tab (in the FILES panel) for programming the automatic launch of cues with second-level precision. Implemented day-of-the-week filtering (convenient for repertory theaters) and automatic chronological sorting of events.
* **Extended Automation (Control Cues):** Introduced new targeted commands (`Target Go`, `Target Stop`, `Target Pause`, `Target Resume`) and a customizable `Target Fade`. Added the `Exit Loop` command for a smooth fade-out of looped ambient tracks, as well as global `Fade All` and `Stop All` macros.
* **Timecode Inspector:** Added timecode generator controls to the **Triggers** tab (activation toggle and start time sliders: hours, minutes, seconds, frames).

### 🛠 Core Stability & Audio

* **Eliminated Audio Dropouts:** Fixed a critical bug where copied (Paste) or replaced (Replace Media) audio files were read directly from the disk. They now correctly connect to the background caching thread (`audioReadAheadThread`), completely eliminating audio stuttering.
* **Safe Audio Patch Removal:** Fixed the "muting" bug when deleting a physical audio output. The program now safely disconnects tracks from the mixer before deletion, shifts routing indices, and reconnects them to the remaining outputs.
* **Crash Protection (Access Violation) in OSC/MIDI:** Completely rewrote the OSC and MIDI message dispatch logic. Eliminated the generation of redundant micro-threads (up to 30 per second with active timecode), which reduced CPU load and prevented program crashes during "hot" removal of devices from the patcher.
* **Network Flood Protection:** Implemented a duplicate filter for timecode OSC packets. The program's logic engine now sends data to the network strictly at the exact moment of a frame change.
* **File Recovery (Relink):** Fixed a critical bug where the audio engine would freeze when searching for missing files. Recovered media are now instantly routed to the sound card, preserving all DSP settings (EQ, compressor, pan, volume).

### 🎨 UI & UX Improvements

* **Unified Control Panel (Flat Design):** The bottom bar buttons have been standardized to a strict design (in the style of lighting consoles and DaVinci Resolve). "Glass" highlights have been removed, and the navigation buttons are vertically aligned with the transport block, freeing up the central area of the interface.
* **Asynchronous Project Loading:** The interface no longer "freezes" when opening heavy shows. Added a semi-transparent overlay with a smooth progress bar and a processed cues counter.
* **Safe Exit to HUB:** Added a micro-delay with a `Closing Project...` animation to safely unload heavy audio buffers from memory. The `HOME` button is now strictly locked when **FedorWall** mode is active, preventing accidental exits during a show.
* **Fast Inspector Navigation:** Added **F1 – F5** hotkeys for instant switching between inspector tabs, complete with a smart expand function for the collapsed panel.
* **Safe Editing (Undo/Redo):** All timecode sliders and toggles are now linked to the global `UndoManager` (`Ctrl+Z`).
* **Dummy Target Routing:** Added a **"--- None ---"** option to the global timecode routing settings. This allows you to disable transmission to a specific port without having to delete the OSC device from the patcher.

### 🐛 Bug Fixes

* **Target Offset (Off-by-one Error):** Fixed the logic for populating `Target Cue` lists in dropdown menus. Empty elements (Memo, Wait, etc.) are now correctly ignored when passing IDs, preventing target selection misses.
* **FPS Conflict:** Fixed a frame rate saving error in Global Settings, where the **29.97 FPS** and **30 FPS** values conflicted with each other.
* **Port Indexing:** Fixed index shifting when saving the target OSC port for timecode.
* **Lambda Function Stability:** Fixed internal reference capture compilation errors, ensuring stable rendering of timecode sliders during mass cue selection.
