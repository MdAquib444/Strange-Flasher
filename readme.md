# Strange Flasher

**App Icon:** [`app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml`](app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml)

An open-source Android application built to display short, high-visibility text messages across the screen so they can be read from a distance—ideal when speaking out loud is impractical, noisy, or out of reach.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84.svg?logo=android&logoColor=white)](https://developer.android.com)
[![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen.svg)]()

---

## Overview

**Strange Flasher** turns your phone screen into a clean, readable display board for quick visual communication. Enter a short message (up to 20 characters), pick a high-contrast theme, and show it clearly to someone across a room, street, crowd, or noisy space.

### Key Features

- **Distance-Friendly Display:** Large, responsive typography designed for quick legibility from afar.
- **Landscape-First Stage:** Automatically rotates and frames text cleanly for wide horizontal viewing, while adapting to landscape orientation.
- **10 Built-In Themes:** Switch quickly between high-contrast and stylized themes—including *Classic Dark*, *Pure Light*, *Neon Cyber*, *Taxi Alert*, *Royal Gold*, *Matrix Green*, *Crimson Red*, *Ocean Blue*, *Synthwave*, and *Amber Retro*.
- **Pinch, Drag & Zoom:** Inspect or adjust framing with touch pinch-to-zoom, drag-to-pan, double-tap zoom toggle, and mouse wheel scaling.
- **Focused Input & Validation:** Live character counter (`0/20`) with clear feedback when input exceeds the character limit.
- **Minimal UI Distractions:** Clean splash screen, straightforward input card, and quick theme/close controls on the display screen.

---

## 📱 App UI Screenshots

| Synthwave Mode | Input Screen |
| :---: | :---: |
| ![Synthwave Screen](screenshots/screenshot1.png) | ![Input Screen](screenshots/screenshot2.png) |

---

## How It Works

1. **Launch:** Opens with a brief splash screen (`v1.0.0`) before presenting the input screen.
2. **Enter Info:** Type your message (up to 20 characters) into the input field and monitor the character count.
3. **Flash Screen:** Tap **Flash Now** to render the message full-screen with the selected theme.
4. **Customize & Navigate:** Cycle through themes with the theme button, zoom/pan if needed, or tap **✕** to return and enter a new message.

---

## Tech Stack

- **Target Platform:** Android (WebView / Hybrid or Native Android wrapper)
- **Core Web Layer:** HTML5, CSS3, Vanilla JavaScript
- **Author:** Aakib

---

## Getting Started (Local / Web Preview)

Since the core interface is a self-contained single-file web view, you can preview or test it locally before bundling into an Android project:

1. Clone the repository:
   ```bash
   git clone https://github.com/MdAquib444/Strange-Flasher.git
   ```
