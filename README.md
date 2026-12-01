# 🧪 Color Sort — Bottle Sorting Puzzle

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![HTML5 Canvas](https://img.shields.io/badge/Canvas-2D%20Physics-orange.svg)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![Web Audio API](https://img.shields.io/badge/Web%20Audio-Procedural%20%2B%20Reverb-green.svg)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![Offline Ready](https://img.shields.io/badge/Setup-Zero%20External%20Assets-brightgreen.svg)]()

> A calm, offline-friendly **liquid bottle sorting puzzle** built with HTML5 Canvas 2D, exact geometric tilt-and-pour physics, a DFS-verified procedural level generator, and a synthesized Web Audio API soundscape. Sort matching color layers into bottles at your own pace with no timers, no ads, and zero external runtime requests.

---

## 🌟 Key Features

### 🧩 Puzzle Engine & Solvable Level Generation
- **Deterministic Seeded Levels**: Generates levels across **12 vibrant colors** using a seeded PRNG (`mulberry`), verified for solvability by an integrated **DFS puzzle solver** (`solve`).
- **Evolving Level Mechanics**:
  - **Level 1 Interactive Tutorial**: Animated hand-guided walkthrough introducing tap-to-lift and pour mechanics.
  - **Tricky Sort Levels**: Higher-color-count challenge stages (`L >= 9 && L % 10 === 9`) with dedicated visual badges and higher coin rewards.
  - **Hidden Layers (`?`)**: Face-down mystery liquid layers (unlocked from Level 11) that flip and sparkle when uncovered at the top of a bottle.
  - **Tall Bottles**: Extended **6–8 layer** bottles (introduced from Level 16) that test deeper planning.
- **Level Select & Milestones**: Scrollable Level Select grid (`Select Level`) tracking completed, current, tricky, and locked levels, plus **Milestone** celebrations and `+100` coin bonuses every 10 levels.

### 🫧 Physics-Based Glass & Liquid Rendering
- **Cubic Bézier Bottle Silhouettes & Tilt Solver**: Computes exact polygon intersection areas (`areaBelow`, `levelFor`, `lipAngle`) so liquid levels stay volume-accurate as bottles lift, tilt, and pour into target necks.
- **Tactile Visual Polish**: Specular glass highlights, wooden shelves, cork-pop completion animations, sloshing surface waves, rising bubbles, splash droplets, star bursts, and celebration confetti.
- **Self-Contained Artwork & Typography**: Embeds the `Fredoka` display font (SIL Open Font License 1.1) and all SVG illustrations directly in the bundle for instant offline loading.

### 🧰 Boosters & Coin Economy
- **Undo** (`Ctrl/Cmd + Z`): Step back through up to 60 saved move snapshots.
- **Shuffle**: Solver-verified remixing of all unsorted liquid layers on the shelves.
- **+ Bottle**: Adds up to 2 small half-capacity empty bottles for extra breathing room.
- **Coins & Daily Gift**: Earn coins from level completions (with animated flying coin pickups), milestone bonuses, and a free **Daily Gift** (`+75` coins once per day) to restock or use boosters directly.

### 🎵 Procedural Web Audio & Settings
- **Synthesized Audio with Convolution Reverb**: Real-time Web Audio engine generating glass clinks, pitch-swept liquid pouring (`sPour`), bubbling, reveals, celebration chimes, and a gentle 4-chord ambient melody loop.
- **LocalStorage Persistence**: Automatically saves level progress, coin balance, booster inventory, tutorial/tip flags, and Sound/Music/Haptics preferences under `color_sort_data`.

---

## ⌨️ Controls

| Input | Action |
| :--- | :--- |
| **Tap / Click Bottle** | Lift/select a bottle, then tap a matching-top or empty bottle to pour |
| **Tap Selected Bottle** | Lower/deselect the currently lifted bottle |
| <kbd>Ctrl</kbd> / <kbd>Cmd</kbd> + <kbd>Z</kbd> | Use **Undo** booster (during gameplay) |
| <kbd>Esc</kbd> | Close popup / Open Settings in-game / Return Home from Level Select |

---

## 🛠️ Technologies Used

- **HTML5 Canvas 2D**: High-DPI (`devicePixelRatio` up to `2×`) liquid, bottle, shelf, backdrop, and particle rendering.
- **Vanilla JavaScript, HTML5 & CSS3**: Zero frameworks, zero external dependencies, and a multi-breakpoint responsive layout system supporting portrait phones, tablets, laptops, and ultra-wide/shallow landscape screens.
- **Web Audio API & LocalStorage**: Procedural audio synthesis, generated impulse-response reverb, and offline client-side persistence.

---

## 📁 Project Structure

```text
color-sort/
├── index.html        # App shell, Home/Level Select/HUD screens, tutorial hand, and modals
├── style.css         # Embedded Fredoka font, cozy theme styling, shelf bottles, and responsive breakpoints
├── script.js         # SVG art, DFS solver, liquid physics renderer, boosters, audio engine & UI
├── README.md         # Project documentation
├── LICENSE           # MIT License
└── .gitignore        # Git ignore rules
```

---

## 🚀 Setup & Running Locally

**Color Sort** is completely self-contained with zero build steps or external network dependencies.

### 1. Clone the repository
```bash
git clone https://github.com/jigarsonani1012/color-sort.git
cd color-sort
```

### 2. Run locally
- **Option A**: Open `index.html` directly in any modern browser.
- **Option B**: Serve via a local HTTP server:
  ```bash
  # Using Python
  python -m http.server 8000

  # Using Node.js
  npx serve .
  ```
- Open `http://localhost:8000` in your browser.

---

## 📄 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details. The embedded **Fredoka** font is licensed under the SIL Open Font License, Version 1.1.
