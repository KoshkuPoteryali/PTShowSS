# =============================================================================
#  _____ _______ _____ _                     _____  _____ 
# |  __ \__   __/ ____| |                   / ____|/ ____|
# | |__) | | | | (___ | |__   _____  _ _ _ | (___ | (___  
# |  ___/  | |  \___ \\| '_ \\ / _ \\ \\/ \\/ /  \\___ \\ \\___ \\ 
# | |      | |  ____) | | | | (_) \\     /   ____) |____) |
# |_|      |_| |_____/|_| |_|\\___/ \\_/\\_/   |_____/|_____/
# =============================================================================
#                      Advanced Live Audio & Show Control
# =============================================================================

PTShowSS (Puppet Theater Show Sound System) is a specialized, professional live audio playback and show control software designed for theatrical performances and live events. The program is built on the paradigm of theatrical "Cues" and is designed by practicing sound designers to ensure maximum speed, ergonomics, and reliability under the extreme conditions of live theater production.

This is the Release Candidate (RC) of version 1.0.0, distributed absolutely free of charge. The application is fully ready for public release and hosting complex multi-channel performances.

--------------------------------------------------------------------------------
[★] KEY FEATURES OF THE RELEASE CANDIDATE
--------------------------------------------------------------------------------

1. INTUITIVE PROJECT HUB
   The startup screen provides instantaneous access to recent shows.
   * [★] Pin-to-Top System: Pin important projects to the top of the list (highlighted with an orange star ★). Sorting prioritizes pinned shows, followed by the last opened date.
   * Shift Log / Project Notes: Integrated text editor to keep technical logs of the project. Notes are saved automatically when the editor loses focus, eliminating the risk of losing critical shift handovers.
   * Secure Management: Quickly remove files from the list or move project files to the system Trash (Move to Trash) directly from the right-click context menu.

2. INTEGRATED SCRIPT EDITOR & AUTO-SCROLL
   Deep integration of the play's text/script with the cue playlist.
   * Drag-and-Drop Tagging: Dragging a cue from the playlist table and dropping it into the text editor automatically generates a binding tag like `[Q#ID]` (or `[Q#Row_Number]` if the cue is unnumbered) at the drop location.
   * Smart Tracking Mode (Scroll: ON): When a cue is fired, the program automatically searches the play text for its tag, centers the view on the script line, and highlights it with a semi-transparent orange bar and a bold left edge.
   * Auto-Scroll Toggle: Instantly toggle automatic tracking using the transport bar button or the Ctrl+J shortcut.

3. SCRIPT NOTES SIDEBAR
   * Toggled Sidebar (Ctrl+N): A slide-out panel on the right, split into three distinct physical sections: "Previous", "Current", and "Next" cue notes.
   * Rapid Notation: The "Current" cue block is fully editable, allowing the sound operator to write and modify cues' remarks in real time during a rehearsal — changes sync instantly with the selected cue properties.

4. THE ROBUST "FEDORWALL" OPERATOR PROTECTION
   A dedicated lock mode designed to freeze the project structure before the curtain rises.
   * Production Mode (Ctrl+G): Disables all destructive structural actions (deleting, reordering cues, dragging new files into the playlist).
   * Accidental Click Prevention: Locks interactive waveform editing, closes and disables the main Setup menu, and blocks Inspector parameter tweaks.
   * Auto-Collapse: Engaging FedorWall automatically folds the Inspector panel down, maximizing screen space for the main cue playlist.
   * Exit Protection: In FedorWall mode, the application ignores accidental close attempts (clicking the 'X' button or typical window kill commands), keeping the live show 100% safe.

5. LOSS OF FOCUS WARNING (RED SCREEN OF PROTECTION)
   * The worst nightmare of a live show sound engineer is the application window losing system focus, causing hotkeys to ignore presses because another background app was clicked.
   * PTShowSS features active system focus tracking. If the window loses focus, the entire UI is overlaid with an intense flashing red border and a high-contrast warning banner: "APP OFFLINE! CLICK ANYWHERE TO REGAIN FOCUS" (flashes twice per second).

6. NEW PLAYLIST CUE TYPE
   * Multi-file Cues: Group entire background loops, ambient tracks, or foyer music lists inside a single playlist cue.
   * Shuffle Mode: Randomizes track playback to maintain non-repetitive atmospheres in the lobby or during intermissions.
   * Dynamic Status Indicator: Instead of a static cue name, the playlist cue row dynamically displays the active playing track in the format `Cue_Name > [Track_Name]` along with an integrated marquee progress bar.

7. COMPREHENSIVE REAL-TIME DSP (DSP PAGE)
   Every audio cue processes sound through an independent, real-time effects rack:
   * 3-Band Equalizer (Low-Shelf at 250 Hz, Mid-Peak at 1000 Hz, High-Shelf at 4000 Hz) with a smooth ±24 dB gain range.
   * Dynamic Compressor (Threshold from -60 to 0 dB, Ratio from 1:1 to 20:1, with fixed 10ms Attack and 100ms Release parameters) utilizing highly optimized DSP algorithms.
   * Reverb Unit featuring adjustable Room Size, Damping, and Wet level sliders for spatial tailoring.

8. SAFE PREVIEW & INTEGRATED FILE MANAGER
   * Fast Files-Bar (Ctrl+F): A slide-out panel on the left giving access to local directories and pinned workspace folders (Local Pins).
   * Show Spill Prevention (Safe Preview): Single-clicking a file in the browser triggers a quiet local preview. However, if any cue is currently live on stage (playing from the main playlist), the preview is automatically MUTED and a safety warning is logged. Zero accidental sound leaks into the house!

9. PROFESSIONAL ROUTING (AUDIO, MIDI, OSC SETUP)
   * Audio Patch Manager: Route any audio cue into independent stereo pairs on multichannel audio interfaces, completely bypassing the OS mixer. Supports custom patch naming and clean ASIO / CoreAudio configurations.
   * OSC Patch Manager & Input Listener: Direct network dispatch to lighting boards (GrandMA, Chamsys) and media servers. The built-in OSC receiver processes incoming trigger commands (default port 8000) for complete remote show operation.
   * MIDI Patch Manager: Full integration with hardware surfaces.
   * Smart AKAI Auto-Connect: At startup, PTShowSS scans MIDI inputs and automatically maps any controller with "Akai" in its name.
   * MIDI Learn (CC & Note mapping): Bind master volume, Panic Fade timers, and core transport actions (GO, STOP ALL, FADE ALL, cue navigation) directly to physical knobs, faders, and buttons.

10. EXPEDIENT WORKSPACE BUNDLE EXPORT
    * "Pack Show for Road" function (File -> Export Project Bundle).
    * Automatically aggregates and copies all referenced audio files (including multi-file playlists) into a unified `AudioFiles` subdirectory.
    * Performs on-the-fly format conversions (to WAV, AIFF, FLAC, MP3, OGG) and sample rate conversion (to 44.1kHz or 48kHz) using high-quality background resampling.
    * Re-maps the project XML manifest with clean relative paths, saving it as `ShowBundle.xml` for seamless launch on any target machine without broken links.

11. ON-THE-FLY FILE OPERATIONS
    * Quick Normalize: Background peak calculation that matches the selected cue levels to 0 dB in a non-destructive manner.
    * Safe Replace Media: The "Replace File..." action lets you replace the underlying audio file of a cue while preserving all current fade durations, volume levels, panning positions, DSP settings, and custom Cue Points.

12. MAXIMUM RELIABILITY (CRASH RECOVERY & LIVE LOGGING)
    * Shadow Backups: Discrete, silent background saves to `autosave.crashcopy` every N minutes (configurable from 1 to 30 minutes in Preferences).
    * Crash Restoration: If the system crashes or loses power, the next launch automatically detects the shadow copy and prompts the user to restore the exact state of the project.
    * Live Show Log: All operator actions, triggers, outgoing OSC commands, and incoming MIDI CC messages are written to an asynchronous console log viewer (View -> Show Logs) and saved to disk.

--------------------------------------------------------------------------------
[📖] INTERFACE LAYOUT & QUICK START DIAGRAM
--------------------------------------------------------------------------------

+-----------------------------------------------------------------------+
| [File] [Edit] [Cues] [Setup] [View] [Help]                    [12:00] |
+-----------------------------------------------------------------------+
|  ///////////\\      INTERACTIVE WAVEFORM DISPLAY          /////////\\ |
+------------------------------------+----------------------------------+
| Q# | Type     | Name               | Output | Script Notes (Ctrl+N)   |
|----|----------|--------------------|--------|-------------------------|
| A1 | [AUDIO]  | Intro Music        | Patch1 | [A1 Intro Music]        |
| A2 | [AUDIO]  | Thunder Hit        | Patch1 | Cue Line: "Oh, storm!"  |
| PL | [PLAYLIST| Foyer (Shuffle)    | Patch1 | Start before show       |
| O1 | [OSC]    | Go Light Cue 5     | Network| To lighting console     |
|    |          |                    |        |                         |
+------------------------------------+----------------------------------+
| [ Basics ] [ Audio ] [ DSP ] [ Triggers ] [ Cue Points ]             |
|                                                                      |
| Q#:   [A2        ]      Audio Dev: [ Patch1 (Main Out) v ]           |
| Name: [Thunder Hit]     Replace:   [ Replace File...     ]           |
+-----------------------------------------------------------------------+
| [> GO ] (Space/Enter)         [ STOP ALL ] [ PAUSE ALL ] [ FADE ALL ] |
| [00:01:23.4] (Timer)          MASTER VOL: [ -2.4 dB ]   [--O--]       |
| [FedorWall: OFF/ON]           PANIC FADE: [ 3.0 s   ]   [--O--]       |
+-----------------------------------------------------------------------+

*   [Adding Files] - Drag and drop any audio file (.wav, .mp3, .flac) from your OS File Explorer directly into the cue playlist table.
*   [Waveform Editing] - Use the Start At / End At sliders to crop the playback area. Shift + Left Click places the Start marker, and Shift + Right Click places the End marker on the waveform.
*   [Visual Fades] - Yellow Fade-In and Fade-Out lines are plotted directly on the waveform. Click and drag the yellow handles on the waveform to set fade times!
*   [Right-Click Waveform] - Adds a custom Trigger Point (Cue Point) along the timeline.

--------------------------------------------------------------------------------
[⌨] MASTER HOTKEYS (DEFAULT CONTROL MAP)
--------------------------------------------------------------------------------

Global playback control keys (re-mappable in Preferences):
*   [ Enter (Return) ]  : GO (Fire active highlighted cue)
*   [ Backspace ]       : STOP ALL (Kill all playback immediately with Stop Tail)
*   [ P ]               : PAUSE ALL (Global pause/unpause toggle)
*   [ ] ]               : FADE ALL (Smooth fade-out of all cues based on Panic time)

Selected Cue row actions:
*   [ Spacebar ]        : PAUSE SELECTED (Pause/resume the highlighted cue)
*   [ V ]               : STOP SELECTED (Stop the highlighted cue with configured fade)
*   [ F ]               : FADE SELECTED (Manually trigger a smooth fade-out on the cue)
*   [ E ]               : Toggle Group Mode (Normal / Exclusive Cut / Fade Others)

Interface view toggles & fast actions:
*   [ Ctrl + G ]        : Toggle FedorWall protection mode on/off
*   [ Ctrl + J ]        : Toggle script auto-scroll tracking on/off (Scroll: ON/OFF)
*   [ Ctrl + F ]        : Show/hide FileManager (Side file browser)
*   [ Ctrl + P ]        : Show/hide ScriptEditor (Text script workspace window)
*   [ Ctrl + N ]        : Show/hide Script Notes Sidebar (Prev/Curr/Next)
*   [ Ctrl + I ]        : Toggle main Inspector panel folding
*   [ Ctrl + Z ]        : Undo last configuration edit
*   [ Ctrl + Shift + Z ]: Redo action (Ctrl + Y also supported)
*   [ Alt + Enter ]     : Toggle Full Screen mode
*   [ Insert ]          : Add new Audio Cue (Opens OS file selection dialog)
*   [ Delete ]          : Delete selected cue rows from the playlist

--------------------------------------------------------------------------------
[📋] TRIGGERS, TRANSPORT ACTIONS & CUE TARGETS
--------------------------------------------------------------------------------

Each cue's behavior can be automated inside the "Triggers" property tab:
*   On Start: Do Nothing / Select Next / Play Next / Select Custom (by Q# ID) / Play Custom (by Q# ID).
*   On End: Automatically execute the same action subset once playback finishes (ideal for seamless "auto-follow" scene chains).
*   Pre-Wait / Post-Wait: Add specific start delays and tail padding around cues.
*   Looping: Set explicit loop counts (1x, 2x, ...) or continuous loop (INF) for seamless ambient backdrops.

*   EASTER EGG: Renaming any cue to "PetrPetrovich" triggers the golden rule of live sound: "If you can't hear the artists, turn the music down."

--------------------------------------------------------------------------------
[🛡] DISCLAIMER & CREDITS
--------------------------------------------------------------------------------
*   Lead Developer & Architect: Vladimir Sviridov
*   On-Stage Testing: Egor Gorbunov
*   QA & OSC Integration: Alexander Kolesov
*   Feedback & Bug Reports: xturbopenguinx@gmail.com
*   Framework: JUCE

DISCLAIMER: This software is provided "AS IS", without warranty of any kind, express or implied. The authors are not liable for any equipment failures, data loss, or live show interruptions during use. The user assumes all operational risks.

Break a leg! Have a safe and reliable show at the console!

A lightweight, portable Show Control and audio playback alternative for Windows/Linux. Built for live theatre, OSC, and MIDI routing.
