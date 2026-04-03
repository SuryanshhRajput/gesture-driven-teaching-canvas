<div align="center">

# ✦ AirDraw — Gesture-Driven Teaching Canvas

**Draw in the air using your fingertip. No mouse. No stylus. Just your hand.**

[![Live Demo](https://img.shields.io/badge/Open%20in%20Browser-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](#getting-started)
[![MediaPipe](https://img.shields.io/badge/MediaPipe%20Hands-FF6F00?style=for-the-badge&logo=google&logoColor=white)](https://mediapipe.dev/)
[![Vanilla JS](https://img.shields.io/badge/Vanilla%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5%20Canvas-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)

![AirDraw Banner](https://raw.githubusercontent.com/SuryanshhRajput/gesture-driven-teaching-canvas/main/assets/banner.png)

> A real-time, gesture-controlled teaching canvas powered by **MediaPipe Hands**. Point your index finger at the camera and start writing on thin air — perfect for lectures, presentations, and tutorials.

</div>

---

## 🎬 Demo

| Gesture | Action |
|---|---|
| ☝️ Index finger up | Draw / write |
| ✌️ Index + middle finger | Swipe to cycle tools |
| ✊ Closed fist (hold) | Erase |
| 🖐️ Open palm (hold ~1.2s) | Clear entire canvas |

---

## ✨ Features

### 🖊️ Drawing Tools
- **Pen** — solid, crisp strokes in any color
- **Highlighter** — 35% opacity wide strokes for annotation
- **Eraser** — destination-out compositing (erases to transparency, video shows through)

### 🎨 Color Palette
Six curated colors — White, Red, Blue, Green, Yellow, Purple — selectable via toolbar or gesture cycling.

### 🤖 Gesture Recognition
- Powered by **MediaPipe Hands** with 21 landmark detection
- **Frame-count confirmation gate** — destructive gestures (erase) require 10 consecutive frames before activating, preventing accidental triggers
- **Draw-exit cooldown** — 400ms block on erase after leaving draw mode, eliminating the *"lift finger → brief fist → accidental erase"* bug
- **Strict fist detection** using MCP (base knuckle) landmarks instead of simple pip comparisons

### 🧹 Smoothing Pipeline
Three-stage smoothing for jitter-free strokes:
1. **5-frame Moving Average** — reduces high-frequency noise
2. **Exponential Smoothing** (α=0.35) — makes motion feel fluid
3. **3px Jitter Threshold** — ignores micro-tremors

### 💾 Extra Features
- **30-level Undo** — full pixel-accurate undo with `ImageData` snapshots
- **Save as PNG** — composites webcam feed + drawings into one image
- **Camera toggle** — hide/show the video background
- **Keyboard shortcuts** for all major actions

---

## 🚀 Getting Started

### Prerequisites
- A modern browser (**Chrome 90+ recommended**)
- A webcam
- No installations, no build tools, no dependencies

### Run Locally

```bash
git clone https://github.com/SuryanshhRajput/gesture-driven-teaching-canvas.git
cd gesture-driven-teaching-canvas
```

Then simply **open `index.html` in Chrome**:

```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

> ⚠️ **Allow camera access** when the browser prompts. This is required for hand tracking.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `P` | Switch to Pen |
| `H` | Switch to Highlighter |
| `E` | Switch to Eraser |
| `Z` | Undo last stroke |
| `Delete` / `Backspace` | Clear canvas |
| `C` | Toggle camera on/off |
| `Ctrl+S` / `Cmd+S` | Save drawing as PNG |

---

## 🏗️ Architecture

```
┌──────────────────────────────────────┐
│  landmark-canvas  z:11               │  ← Hand skeleton overlay
│  canvas           z:10               │  ← Your drawings (persistent)
│  vignette         z:9                │  ← Dark edge effect (CSS)
│  <video>          z:auto             │  ← Live webcam feed (mirrored)
└──────────────────────────────────────┘
  + Fixed UI (toolbar, badges)  z:30+
```

The entire application is a **single `index.html` file** — zero build step, zero dependencies to install. All libraries are loaded via CDN.

### Data Flow

```
Webcam → MediaPipe → 21 Landmarks
                           │
                    detectGesture()
                           │
           ┌───────────────┴───────────────┐
      Frame-count gate               Cooldown check
           │                               │
    confirmedGesture                 blocked if too soon
           │
   ┌───────┴────────┐
 draw/erase      select/clear
   │                   │
applySmoothing()   Tool cycle /
→ Canvas 2D API    Hold timer
```

---

## 🧠 Gesture Detection Logic

MediaPipe delivers 21 normalized `(x, y, z)` landmarks per hand. The gesture engine uses:

```js
// Finger is UP: tip y-coordinate is clearly above the PIP knuckle
isExtended(lms, tipId, pipId) → tip.y < pip.y - 0.025

// Finger is FOLDED (for fist): tip is below the MCP base knuckle
isFolded(lms, tipId, mcpId)  → tip.y > mcp.y - 0.01
```

| Gesture | Detection Rule |
|---|---|
| ☝️ Draw | index up, middle/ring/pinky down |
| ✌️ Select | index + middle up, ring/pinky down |
| 🖐️ Clear | all four fingers up |
| ✊ Erase | all four fingers **clearly folded** past MCP |
| — Idle | any other combination |

### Confirmation Frames

Erase requires **10 consecutive frames** (~330ms at 30fps) before activating. Draw only needs 2 frames for instant feel.

```
Gesture     Frames required
─────────── ───────────────
draw        2   (~66ms)
select      4   (~133ms)
erase       10  (~330ms)  ← prevents accidental erase
clear       4   (+ 1.2s hold timer)
```

---

## 🎨 Design System

Built with **glassmorphism** aesthetics:

```css
/* Floating toolbar */
background: rgba(10, 10, 20, 0.75);
backdrop-filter: blur(24px) saturate(180%);
border: 1px solid rgba(255, 255, 255, 0.1);
```

Color palette uses HSL-tuned neon accents on a `#0a0a0f` dark background. Typography from Google Fonts (**Inter** + **Outfit**).

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 Canvas 2D API | Drawing, compositing, undo |
| MediaPipe Hands (CDN) | Real-time 21-point hand landmark detection |
| MediaPipe Camera Utils | Webcam frame loop |
| Vanilla JavaScript | All application logic |
| CSS3 | Glassmorphism UI, animations, layout |
| Google Fonts | Inter + Outfit typography |

---

## 📁 Project Structure

```
gesture-driven-teaching-canvas/
│
├── index.html          # Entire application (HTML + CSS + JS)
└── README.md           # You are here
```

---

## 🔧 Configuration

You can tune these constants at the top of the `<script>` block in `index.html`:

```js
const SMOOTH_ALPHA          = 0.35;   // Exponential smoothing (lower = smoother)
const JITTER_THRESH         = 3;      // Pixels — ignore micro-movements below this
const AVG_WINDOW            = 5;      // Moving average frame window
const CLEAR_HOLD_MS         = 1200;   // ms to hold open palm before canvas clears
const DRAW_EXIT_COOLDOWN_MS = 400;    // ms to block erase after leaving draw mode
const GESTURE_CONFIRM_FRAMES = {
  draw:   2,
  select: 4,
  erase:  10,   // increase this if you still get accidental erases
  clear:  4,
};
```

---

## 🤝 Contributing

Pull requests are welcome! If you have suggestions for improving gesture accuracy, smoothing, or adding new tools, feel free to open an issue or PR.

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

<div align="center">

Made with ☝️ and a webcam

**[⬆ Back to top](#-airdraw--gesture-driven-teaching-canvas)**

</div>
