# Carnival Visual Effects

[![HTML](https://img.shields.io/badge/Language-HTML-orange?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **[Visit the project website](https://carnivalvisualeffects.mirconegri.com)**

A standalone, audio-reactive web visualizer built with HTML5 Canvas and vanilla JavaScript, designed to drive projection screens at live events synced to music in real time.

Originally built for a Carnival DJ set at a university dormitory. The constraint was tight: no time to learn a dedicated VJing tool, no budget for software licenses, and a need to run fullscreen on a laptop already handling audio output. A single self-contained HTML file opening in a browser tab solved all three problems simultaneously.

> **This repository ships two standalone versions.** They are not interchangeable — read [File Versions Explained](#file-versions-explained) before choosing which one to open.

## Table of Contents

- [Preview](#preview)
- [File Versions Explained](#file-versions-explained)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Design Decisions](#design-decisions)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration and Environment](#configuration-and-environment)
- [Contributing](#contributing)
- [License](#license)

## Preview

<table align="center">
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="gif/video1.gif" width="100%"><br><br>
      <b>Quantum Nodes & Liquid Blob</b><br>
      Interconnected audio-reactive nodes and beat-synced fluid dynamics
    </td>
    <td align="center" width="50%" valign="top">
      <img src="gif/video2.gif" width="100%"><br><br>
      <b>Oscilloscope & Audio Spark</b><br>
      Frequency-based waveform distortion with triggered particle sparks
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <img src="gif/video3.gif" width="100%"><br><br>
      <b>Flowing Waves & Particle Storm</b><br>
      Phase-shifting sine waves rendered within a chaotic particle field
    </td>
    <td align="center" width="50%" valign="top">
      <img src="gif/video4.gif" width="100%"><br><br>
      <b>Fractal Sync</b><br>
      Recursive geometric structures scaling to bass frequencies
    </td>
  </tr>
</table>

*Previews captured from the extended version — see the comparison table below for what differs in the base version.*

## File Versions Explained

| | `pattern-drawer.html` (base) | `pattern-drawer_audio_sync_&_image.html` (extended) |
|---|---|---|
| Pattern count | 14 | 22 |
| Pattern rotation | Random order | Sequential, cycling in order |
| Logo overlay | Not present | Centered overlay cycling through `image0.png`, `image1.png`, ... on each switch (wrapping back to `image0.png` when the next index is missing), scaling and fading with each hit |
| Manual BPM fallback | Not present | `+` / `-` keys adjust a simulated BPM in steps of 5 (clamped to 30–300) while the microphone is inactive; ignored once the microphone is active |
| Filler layer | Not present | Dynamic filler background on 10 of the 22 patterns; always drawn on those patterns, with no width or aspect-ratio check, so it is not adaptive to ultrawide screens |
| On-screen status | `Click for Mic` prompt, `MIC ACTIVE` flash (2 s) or `MIC ERROR / DENIED`, and the pattern name in debug mode | No mic or pattern status text; only a `BPM: <value>` pop-up (bottom right, fades after 1 s) when `+` / `-` is pressed |
| Auto-rotation timing | The time check in `animate()` respects `minutesPerPattern` (3 min default); debug mode rotates every 5 s (`debugInterval`) | The time check in `animate()` is hardcoded to 5 s in both normal and debug mode — `minutesPerPattern` / `switchInterval` are defined but never read. Fix in `animate()`: `if (now - this.startTime >= (this.debugMode ? 5000 : this.switchInterval)) this.switchPattern();` (keeps the 5 s debug preview) |

**Which version to use:** the extended file is the actively developed version and is recommended for live events, provided you are aware of the rotation-timing bug above. The base file is simpler and has correctly working timed rotation — use it as a reference if you want to build a lighter variant.

## Features

*Describes the extended version. See the table above for what the base version omits.*

- Audio-reactive engine — syncs visuals to live microphone input via the Web Audio API `AnalyserNode` (FFT-based bass detection drives beat pulses)
- 22 patterns — Oscilloscope, Flowing Waves, Particle Storm, Quantum Nodes, Liquid Blob, Vinyl Grooves, Neon DNA, Audio Sparks, and more
- Logo overlay — centered, at most 23% of the smaller screen dimension, cycling through local image files on every pattern switch and scaling/fading with each hit
- Filler layer — a dynamic background layer on 10 of the 22 patterns (type cycles with the pattern index); it is always on for those patterns and does not adapt to screen width or aspect ratio
- Fallback BPM system — manual `+` / `-` BPM control in steps of 5 (30–300, default 120) while the microphone is inactive, with an on-screen BPM pop-up
- Debug mode (`D` key) — cycles sequentially through every pattern every 5 s for quick preview (the base version also shows the pattern name; the extended version shows no name)
- Zero dependencies — pure vanilla JS, no bundler, no build step

## Tech Stack

- **Core:** HTML5 Canvas (2D context), vanilla JavaScript
- **Audio:** Web Audio API (`AudioContext`, `AnalyserNode`, `getUserMedia`)
- **Build tooling:** none — static files, open directly or serve from any HTTP server

## Design Decisions

**Why vanilla JS instead of a VJing framework or Three.js?** The deployment target was a browser tab on a laptop already under CPU load from audio software. Every added dependency — module bundler, WebGL context, external library — is a potential failure point during a live set. Vanilla Canvas 2D with no build step means the file opens directly in a browser, works offline once served locally, and has no runtime dependencies that could fail to load.

**Why two separate HTML files instead of a single versioned file?** The base file (`pattern-drawer.html`) was the original version used at the event. The extended file was developed afterward with new patterns and the logo overlay system. Keeping them separate means the original working version is always available as a stable fallback if the extended version has issues — a live-event safety net more valuable than a clean repository structure.

**Why `getUserMedia` instead of `AudioContext.createMediaElementSource`?** The visualizer is designed to react to whatever is playing through the room — DJ software, Spotify, a stream — without requiring the audio to be routed through the browser. Microphone input captures the room's acoustic output regardless of source, which is the only approach that works when the audio chain is external to the browser.

## Project Structure

```
CarnivalVisualEffects/
├── pattern-drawer.html                      # Base version — 14 patterns, correct timed rotation
├── pattern-drawer_audio_sync_&_image.html   # Extended version — 22 patterns, logo, BPM, fillers
├── gif/
│   ├── video1.gif
│   ├── video2.gif
│   ├── video3.gif
│   └── video4.gif
├── .gitignore
├── CONTRIBUTING.md
├── README.md
└── LICENSE
```

> Optional user-provided assets for the extended version: `image0.png`, `image1.png`, etc. in the project root (gitignored via `/image*.png`). These are not included in the repository. On each pattern switch the index advances; when the next file is missing the loader wraps back to `image0.png` instead of skipping ahead, and if `image0.png` itself is missing no overlay is shown.

## Getting Started

### Prerequisites

- Any modern browser (Chrome, Firefox, Edge, Safari)
- A local HTTP server — required for microphone access (browsers block `getUserMedia` on `file://` protocol)
- *(Extended version only, optional)* Logo image files (`image0.png`, `image1.png`, ...) in the project root

### Installation

```bash
git clone https://github.com/mirconegri/CarnivalVisualEffects.git
cd CarnivalVisualEffects
```

No build step or package installation required.

## Usage

Start a local server:

```bash
python3 -m http.server 8000
```

Open the version you want:

```
http://localhost:8000/pattern-drawer.html
http://localhost:8000/pattern-drawer_audio_sync_&_image.html
```

Click anywhere on the page once to initialize the `AudioContext` and request microphone permission. The click handler is registered with `{ once: true }`, so if permission is denied, clicking again does nothing — reload the page to retry. Without microphone input the visuals keep running on a simulated beat (fixed tempo in the base version, manual BPM in the extended version).

### Controls

| Key / Action | Effect |
|---|---|
| Click anywhere (first click only) | Initialize audio context and request microphone access |
| `D` | Toggle debug mode — cycles sequentially through all patterns every 5 s (base version shows the pattern name, extended version does not) |
| `N` | Switch pattern immediately and restart the rotation timer (base: a new random pattern, possibly the same one; extended: the next in sequence, also advancing the logo) |
| `+` | Increase manual BPM by 5, up to 300 *(extended version only, mic inactive)* |
| `-` | Decrease manual BPM by 5, down to 30 *(extended version only, mic inactive)* |

## Configuration and Environment

No environment variables or `.env` file. All configuration is in each file's script constants:

| Constant | File | Purpose |
|---|---|---|
| `minutesPerPattern` | Both | Auto-rotation interval in minutes (default 3) — respected by the `animate()` time check in the base version, currently ignored in the extended version, whose check is hardcoded to 5000 ms (see known issue above) |
| `debugInterval` | Base only | Debug-mode rotation interval in milliseconds (default 5000); the extended version has no such field and uses the same hardcoded 5000 ms in both modes |
| `this.bpm` | Extended only | Fallback BPM when no microphone is active (default: `120`, adjusted with `+` / `-` in steps of 5, clamped to 30–300) |
| `image{N}.png` | Extended only | Logo image sequence — provide files in the project root to enable the overlay; a missing index wraps back to `image0.png` |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute.

The rotation-timing bug in the extended version (hardcoded 5000 ms check in `animate()`, see the comparison table for the debug-aware fix) is a known good first issue. New pattern contributions are also welcome — each pattern is a self-contained method in the `Visualiser` class. Open an [Issue](https://github.com/mirconegri/CarnivalVisualEffects/issues) to discuss before implementing.

Maintained by **Mirco Negri** — Computer Science @ UniTrento.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
