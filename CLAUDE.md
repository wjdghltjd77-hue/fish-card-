# CLAUDE.md - FishTag Card Project

## Project Overview

FishTag is a **fishing catch certification card** (조과 인증 카드) — a single-page interactive web application that displays fishing catch data on a premium, holographic-style 3D card. Built for Korean fishing communities.

## Tech Stack

- **Vanilla HTML5 / CSS3 / JavaScript (ES6+)** — no frameworks, no build system, no dependencies
- Single-file architecture: everything lives in `index.html`
- Static deployment — just serve the HTML file directly

## Repository Structure

```
fish-card-/
├── index.html        # Entire application (HTML + CSS + JS, ~318 lines)
├── 다운로드.jfif      # Fish image asset (Korean filename: "download.jfif")
└── CLAUDE.md         # This file
```

## Architecture

### Single-File Design

All markup, styles, and scripts are embedded in `index.html`:
- **Lines 7–130**: `<style>` block — all CSS
- **Lines 132–195**: HTML markup — card structure and UI
- **Lines 197–316**: `<script>` block — all JavaScript logic

### Key Components

| Element | Purpose |
|---------|---------|
| `.card-wrapper` | 3D transform container with perspective |
| `.card` | Visual card with gradient background and border |
| `.holo-overlay` | Rainbow hologram effect (blend mode: screen) |
| `.shimmer` | Rotating stripe pattern overlay |
| `.fish-image-area` | Fish photo with fade-out gradient |
| `.info-area` | Species, stats, location, branding |

### JavaScript Architecture

**State variables** (global):
- `isActive` — whether card is in interactive state
- `rotX`, `rotY` — current rotation (smoothly interpolated)
- `targetRotX`, `targetRotY` — target rotation from input
- `glowX`, `glowY` / `targetGlowX`, `targetGlowY` — hologram glow position

**Core functions**:
- `updateCard()` — animation loop via `requestAnimationFrame`, interpolates state at factor 0.15
- `calcFromPointer(clientX, clientY)` — converts pointer/touch position to rotation targets
- `activate()` / `deactivate()` — toggle active state and CSS class
- `handleOrientation(e)` — maps device tilt (beta/gamma) to card rotation
- `requestPermission()` — iOS DeviceOrientationEvent permission flow

**Event handling**: mouse (enter/move/leave), touch (start/move/end), device orientation, click (sparkle particles).

## Development Workflow

### Running Locally

No build step required. Serve with any static file server:

```bash
# Python
python3 -m http.server 8000

# Node.js (npx)
npx serve .
```

Then open `http://localhost:8000` in a browser.

### No Build / Test / Lint Pipeline

- No `package.json`, no npm scripts
- No test framework
- No ESLint or Prettier configuration
- Testing is manual/visual in the browser

## Code Conventions

- **Naming**: camelCase for JS variables and functions
- **CSS**: class names use kebab-case (e.g., `.card-wrapper`, `.fish-image-area`)
- **Comments**: written in Korean for UI-related notes, English for technical labels
- **Inline everything**: styles in `<style>`, scripts in `<script>` — no external files
- **No semicolons omitted**: standard JS semicolon usage
- **Magic numbers**: animation easing factor is `0.15`, max rotation is `±15°` (mouse) / `±18°` (tilt)

## Card Data (Currently Hardcoded)

- Badge: LEGENDARY, ID: #FT-2025-01213
- Species: 감성돔 (Black seabream), 43cm, 1.8kg
- Date: 2025.12.13
- Angler: @바다낚시꾼
- Location: 거제 은아호

## Key Technical Details

- Card dimensions: 320×460px, fixed size, centered with flexbox
- 3D transforms use `perspective(1000px)` on the wrapper
- Image uses `crossorigin="anonymous"` for potential canvas operations
- iOS requires explicit permission for DeviceOrientationEvent — handled with a button
- Sparkle particles are DOM elements created on click, auto-removed after 1.5s
- `touch-action: none` and `user-select: none` on body for mobile UX
- Viewport: `user-scalable=no` for consistent mobile rendering

## When Making Changes

- Keep the single-file architecture — do not split into separate CSS/JS files unless explicitly requested
- Preserve the Korean language UI text
- Test on both desktop (mouse hover) and mobile (touch/tilt) when possible
- The fish image filename is in Korean (`다운로드.jfif`) — handle encoding carefully
- All animation relies on `requestAnimationFrame` — avoid `setInterval` for visual updates
