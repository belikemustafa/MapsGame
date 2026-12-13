# TerraPin — Global Geography Guesser

A single-file, zero-API-key geography guessing web game. Explore high-resolution satellite imagery or street-level road captures across 5 real-world rounds, drop your pin on the map, and score up to 25,000 points.

**Live Play:** [https://mapsgame.pages.dev](https://mapsgame.pages.dev)

---

## Features

- **Three Imagery Modes**
  - **Satellite View (Zero API Key):** Unlabeled orbital imagery via Google Satellite or Esri World Imagery (with automatic Esri fallback), centered targeting reticle, bounded pan/zoom, and 2 **Zoom Out Clues** (zoom levels `15` → `13` → `11`).
  - **Street Level (Zero API Key):** Road-level dashcam captures from KartaView (`api.openstreetcam.org`) with compass heading display, pan/pinch/wheel zoom, multi-photo cycling (*Next Road View*), and automatic Satellite fallback when no road coverage exists.
  - **Street View 360° (Optional BYO Key):** Interactive Google Street View panoramas when you supply your own Google Maps JS API key in **Options** (stored locally in `localStorage`).
- **125 Curated Global Locations & 7 Region Packs:**
  - *World* (125), *Landmarks & Stadiums*, *India* (22), *Europe* (28), *Asia* (25), *Americas* (26), and *Africa & Oceania* (24).
- **Flexible Guessing Map & Scoring:**
  - Expandable/pinnable Leaflet guess map with 4 zero-API-key styles (*Esri World Street*, *Dark Mode (OSM)*, *Google Roadmap*, and *OpenStreetMap*).
  - Exponential Haversine distance scoring (up to 5,000 pts/round; full 5,000 pts within 150 m) with `km` or `mi` units.
  - Optional round timer (`Unlimited`, `60s`, or `120s` with auto-submit) and **Hardcore Mode (NMPZ)** (No Move, No Pan, No Zoom clues in Satellite mode).
- **Seeded Challenges & Personal Bests:**
  - Deterministic URL hash seeds (`#mode=...&region=...&seed=...`) with one-click *Copy Challenge Link* so friends can play the exact same 5-round expedition.
  - Per-region Personal Best scores and user preferences saved in browser `localStorage`.
- **Keyboard Shortcuts (Desktop):**
  - `M` — Toggle guess map drawer
  - `Z` — Use Zoom Out Clue (Satellite mode)
  - `R` — Recenter current view
  - `Space` — Lock in placed guess / advance to next round
  - `Esc` — Close open modals

---

## Mobile & Phone Compatibility

- **Responsive Phone Layouts (360px–430px):** Adapts seamlessly on narrow viewports (`<= 720px` and `<= 480px`) with a compact icon-based top HUD, single-column mode cards, a 66%-height slide-up bottom-sheet guess map drawer, and touch-friendly `40px–46px` controls (`touch-action: manipulation`).
- **Safe-Area Insets:** Uses `viewport-fit=cover` and `env(safe-area-inset-*)` padding so the HUD, controls, modals, and bottom drawer clear notches and home indicators cleanly.
- **Virtual Keyboard & Viewport Stability:**
  - Sets `interactive-widget=overlays-content` in the viewport meta tag so opening the on-screen keyboard does not squash the stage.
  - Locks `--stable-vh` (`100svh` / JS `window.innerHeight`) against vertical keyboard resizes while still recalculating and calling `invalidateSize()` on genuine width or orientation changes.
  - Enforces `16px` font size on text inputs and selects on touch/mobile devices to prevent iOS Safari auto-zoom, and guards focus/blur scroll restoration to prevent screen jumping.

---

## Tech Stack & Run Locally

- **Stack:** Single-file static HTML5 / CSS3 / vanilla JavaScript (`index.html`), [Leaflet 1.9.4](https://leafletjs.com/), Esri / OpenStreetMap / Google tile layers, and KartaView Street-Level API.
- **Hosting:** Deployed as a static site on **Cloudflare Pages** at [https://mapsgame.pages.dev](https://mapsgame.pages.dev).

### Run Locally

No build tools, package managers, or backend required:

```bash
git clone https://github.com/belikemustafa/MapsGame.git
cd MapsGame
# Open index.html directly in your browser, or serve locally:
python -m http.server 8000
```

Then visit `http://localhost:8000`.