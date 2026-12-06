# My Skreen

<p align="left">
  <a href="https://github.com/4th-aeon/my-skreen-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/4th-aeon/my-skreen-releases?style=flat-square&color=fd3d02&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/4th-aeon/my-skreen-releases/releases">
    <img src="https://img.shields.io/github/downloads/4th-aeon/my-skreen-releases/total?style=flat-square&color=18181b&label=Total%20Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-0078d4?style=flat-square" alt="Windows 10 and 11 64-bit" />
</p>

**My Skreen** is a native, local-first Windows screen recorder and motion studio designed for crisp product demos, tutorials, feature launches, and walkthroughs.

This repository hosts official Windows installers (`*-setup.exe`) and cryptographically signed auto-update manifests (`latest.json`) for My Skreen.

> **[Download the Latest Windows Installer](https://github.com/4th-aeon/my-skreen-releases/releases/latest)**

---

## Key Features

### Native Windows Capture
- **Flexible Capture Modes**: Record your full monitor, a specific application window (with one-click window size presets), or a custom screen region.
- **High-Quality GPU Capture**: Uses Windows DXGI Desktop Duplication (`ddagrab`) where supported with automatic fallback, hardware H.264 encoding (NVENC / AMF / QuickSync / Media Foundation), and full Rec.709 color accuracy.
- **Pause & Resume Mid-Take**: Pause and resume recording seamlessly without splitting your take into multiple projects.
- **Floating Recorder Bar & Teleprompter HUD**: Lightweight, capture-protected floating controls and a built-in scrolling teleprompter that stay invisible in your final recording.
- **System Tray & Global Hotkeys**: Control recording from the Windows System Tray or inside fullscreen apps with customizable global hotkeys (`Ctrl+Shift+R`, `Ctrl+Shift+P`, `Ctrl+Shift+F`).

### Camera & Multi-Track Audio
- **Built-In & External USB Webcams**: Works with laptop webcams and external USB cameras (including devices with built-in microphones), live preview, lip-sync offset, and animated camera layout segments (PiP, spotlight, split, or hidden).
- **Independent Audio Tracks**: Capture microphone audio and system / per-app desktop audio independently, plus import a dedicated **Background Music** track (`.mp3` / `.wav`) with fade-in/out and automatic voice ducking.
- **One-Click Voice Enhancement**: Studio vocal cleanup (high-pass filter, noise reduction, vocal compression, and -14 LUFS loudness normalization) with live preview and export processing.

### Motion Studio, Backdrops & Polish
- **Smooth Auto-Zoom & Cursor Motion**: Automatic click-following zoom segments, spring-smoothed vector cursors, click ripple animations, synthesized click sounds, motion blur, and a liquid-glass magnifier loupe.
- **139 Curated Studio Backdrops**: Includes 43 Windows 11 wallpapers, 42 macOS wallpapers, GPU WebGL2 procedural studio shaders, **Magic Palette** frame-matched backdrops, custom gradients, solids, and uploaded images.
- **Frames, 3D Tilt & Lighting**: Optional browser and window chrome frames, 3D perspective card tilt, adaptive shadows, and subtle studio lighting overlays.
- **Annotations, Privacy & Title Cards**: Add draggable animated arrows, highlight boxes, numbered step badges (`01`, `02`), text and lower-third callouts, blur/pixelate privacy masks, clip fade transitions, and Intro/Outro title cards.
- **Local AI Captions**: On-device Whisper speech-to-text transcription, customizable animated captions, and `.srt` / `.vtt` subtitle export.

### Fast GPU Export & Workflow
- **Hardware-Accelerated WebCodecs Pipeline**: Export crisp video up to **4K 60fps** with GPU zoom sharpening and cooperative background rendering so you can keep editing while exporting.
- **One-Click Export Presets**: Built-in presets for **YouTube 4K60**, **X / Twitter**, **Shorts 9:16**, **Docs GIF**, and **ProRes Master**, plus `I` / `O` In/Out range selection for exporting just a section of your timeline.
- **Zero External Setup**: FFmpeg and FFprobe are bundled directly inside the installer.

---

## Installation

1. Visit the **[Latest Release](https://github.com/4th-aeon/my-skreen-releases/releases/latest)** page.
2. Under **Assets**, download `My-Skreen_<version>_x64-setup.exe`.
3. Run the installer and follow the setup wizard.

### Note About Windows SmartScreen
Because My Skreen is an independently published Windows application, Windows Defender SmartScreen may display a *"Windows protected your PC"* notice on newly published versions until reputation builds up:
1. Click **More info**.
2. Click **Run anyway** to start the My Skreen installer.

All subsequent in-app updates are cryptographically verified using an Ed25519 signature before installation.

---

## System Requirements

| Requirement | Details |
| :--- | :--- |
| **Operating System** | Windows 10 (64-bit, build 1903+) or Windows 11 (64-bit) |
| **Runtime** | Microsoft Edge WebView2 Runtime (pre-installed on Windows 11; installed automatically if missing) |
| **GPU** | DirectX 11 / WebGL2 compatible GPU (hardware H.264 encoder recommended for 4K 60fps recording and export) |
| **Storage** | ~250 MB for installation, plus free disk space in `Videos\My Skreen` for project recordings |

---

## Default Keyboard Shortcuts

### Global Hotkeys (Customizable in Settings, Work in Fullscreen Apps)
| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Shift + R` | Start / Stop Recording |
| `Ctrl + Shift + P` | Pause / Resume Recording |
| `Ctrl + Shift + F` | Drop a Timeline Flag at the current moment |

### Studio Editor
| Shortcut | Action |
| :--- | :--- |
| `Space` | Play / Pause preview |
| `J` / `K` / `L` | Shuttle reverse / pause / forward |
| `I` / `O` | Set Export In / Out range points |
| `S` | Split clip at playhead |
| `Z` | Add zoom segment at playhead |
| `Ctrl + K` | Open Command Palette |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo |

---

## Automatic Updates

My Skreen checks this repository's signed `latest.json` manifest automatically and notifies you inside the app whenever a new version is available. Every update package is signature-verified against the app's embedded public key before applying.

---

## Privacy & Permissions

My Skreen is built to be **100% local and private**:

- **No Cloud Uploads**: Your screen recordings, webcam footage, audio tracks, and transcripts stay strictly on your PC inside `Videos\My Skreen` (`*.myskreen` project folders).
- **No Analytics or Tracking**: My Skreen does not collect usage telemetry, screen contents, or personal data. The only network requests the app makes are checking this repository for signed app updates (and downloading a local Whisper speech model only if you choose to enable AI transcription).
- **Camera & Microphone Access**: Your camera and microphone are only accessed when you explicitly enable live preview or start a recording. My Skreen suppresses embedded browser `localhost` permission popups for a clean native experience, while Windows' built-in **Settings > Privacy & security > Camera** and **Microphone** controls remain in full control of OS-level access at all times.

---

## Bug Reports & Feature Requests

Found a bug or have an idea to make My Skreen better? Open an issue in the **[Issues](https://github.com/4th-aeon/my-skreen-releases/issues)** tab and include:
- Your My Skreen version (found in **About My Skreen**)
- Windows version (Windows 10 or 11)
- Steps to reproduce the issue (and screenshots if helpful)

---

Copyright © 2026 Samuel Tenkorang Osarfo. All rights reserved.
