# Android 17 Cinnamon Bun · API 37

A technical showcase for Android 17 "Cinnamon Bun" (API 37) — covering the AI-first platform direction, adaptive UI, generational garbage collection, privacy upgrades, and developer migration guidance.

**Live site → [android17.vercel.app](https://android17.vercel.app)**

![Android 17 Showcase](assets/readme-screenshot.png)

## 🎥 Demo

Quick tour of the Android 17 showcase — hero, overview, key capabilities, adaptive UI, runtime and memory optimizations, security and privacy, camera and media, and the developer migration roadmap.

https://github.com/user-attachments/assets/a7ecb53c-a1c2-4e44-ab89-f00df031f099

📁 [MP4](docs/demo-walkthrough.mp4) · [WebM](docs/demo-walkthrough.webm)

---

## What's inside

| Section | Description |
|---|---|
| **Overview** | Five-card summary of Android 17's core pillars |
| **Features** | App Bubbles, Screen Reactions, Gaming Mode, AppFunctions & Gemini |
| **Adaptive UI** | Compact → Medium → Expanded → Desktop layout breakdown |
| **Performance** | Generational GC, memory limits, lock-free IPC with animated counters |
| **Security** | Temporary permissions, scoped contacts, post-quantum crypto, Privacy Dashboard |
| **Camera & Media** | RAW14 photography, spatial audio, video editing APIs |
| **Roadmap** | Five-step developer migration timeline |
| **Compare** | Side-by-side comparison with Android 15 and 16 |
| **YouTube** | Embedded Android Developers channel content |
| **FAQ** | Collapsible answers to common developer questions |
| **Simulator** | Interactive Android 17 phone simulator (React, runs at `/simulator`) |
| **3D Bot** | Rotatable Three.js Android bot model |

---

## Tech stack

- **Vanilla HTML / CSS / JS** — no framework on the main page
- **React + Vite** — phone simulator (`simulator/`)
- **Three.js** — 3D Android bot (`three@0.160.0` via CDN import map)
- **Google Fonts** — Inter, Outfit, JetBrains Mono, Material Symbols
- **Vercel** — hosting and CDN

---

## Run locally

```bash
# Clone
git clone https://github.com/BikramGole/android17.git
cd android17

# Start the dev server (no install needed for the main site)
node serve.mjs
# → http://localhost:3000
# → http://localhost:3000/simulator
```

The simulator is pre-built in `simulator-dist/`. To rebuild it:

```bash
cd simulator
npm install --legacy-peer-deps
npm run build
# output goes to ../simulator-dist/
```

---

## Project structure

```
android17/
├── index.html          # Main single-page site
├── style.css           # All styles (variables, layout, animations, responsive)
├── script.js           # Interactivity (scroll reveal, parallax, 3D bot, simulator)
├── serve.mjs           # Local dev server
├── sw.js               # Service worker for offline caching
├── manifest.json       # PWA manifest
├── vercel.json         # Vercel build config and routing rewrites
├── favicon.svg
├── assets/             # Images, video, and 3D model files
├── simulator/          # React + Vite source for the phone simulator
└── simulator-dist/     # Pre-built simulator (served at /simulator)
```

---

## Browser compatibility

The site targets modern evergreen browsers. Cross-browser rendering is verified at **1300 × 680 px** in both Chromium and Firefox. Key compatibility decisions:

- `-webkit-background-clip: text` is applied only to leaf `inline-block` elements, avoiding a Chromium compositing-layer displacement bug that occurs when the property is set on a parent of `inline-block` children.
- The word-reveal heading animation uses `translateY` + `opacity` rather than `rotateX`, which eliminates 3D compositing differences between browsers.
- `.nav-links` uses `flex-wrap: nowrap` to prevent navigation items from wrapping to a second row in Chromium, where font metrics render slightly wider than Firefox.

---

## License

This project is a fan-made technical showcase and is not affiliated with or endorsed by Google LLC. Android is a trademark of Google LLC.
