# Figma Design Sync Document

> Figma file: phx-game (JpB4wF0hrEKVRprQVH66xg · Page 1)  
> Review date: 2026-05-30 · Last updated: 2026-05-31  
> Purpose: Document the current state of the design file as a reference baseline for phased implementation

⚠️ **Usage note**: This document is a snapshot taken at review time. Some details are still being refined — refer to the latest Figma file when implementing. This document provides direction and intent, not pixel-perfect specifications.

---

## I. Full Game Flow (Screens Designed in Figma)

### Sequence 1 — Intro Narrative (Pure Black + Pixel Font) ✅ Implemented

Screen-by-screen text progression, click to advance. Implemented as `introScreens[0–10]` in main.js.

| Code index | Figma Frame | node-id | Content |
|---|---|---|---|
| 0 | Frame 8 | 36:10 | `YEAR: 4144` |
| 1 | Frame 9 | 36:18 | World-building: augmentation is now legal, widespread, affordable… |
| 2 | Frame 10 | 36:41 | "Every procedure requires full anesthesia." |
| 3 | Frame 11 | 36:45 | "And every time you go under — your mind slips through the cracks into a place that shouldn't exist." |
| 4 | — | — | **story_intro_5.png** (image, full screen) |
| 5 | Frame 23 | 76:251 | Anesthesia lines: "Breathe normally." / "This is a standard augmentation." / "You won't feel a thing." / "Count backwards from ten." |
| 6 | Frame 27 | 76:289 | "Ten…" (vignette: closing_1) |
| 7 | Frame 29 | 79:324 | "Nine…" (vignette: closing_2) |
| 8 | Frame 30 | 80:2 | "Eight…" (vignette: closing_3) |
| 9 | Frame 25 | 76:270 | "..." |
| 10 | Frame 28 | 79:302 | `> ENTER <` (click to enter) |

**Note**: Countdown implemented as Ten / Nine / Eight only (3 screens), not the full 10-to-1 sequence from Figma. GS sequence begins at index 11.

---

### Sequence 2 — GS Sequence (Street Greeting) ✅ Implemented

Cyberpunk abandoned-station scene, Phoenix standing on the street, with an oval vignette edge effect. Uses **Figma composite export** — Phoenix position is baked into the image, no coordinate adjustment needed.

| Code index | Figma Frame | node-id | Asset | Notes |
|---|---|---|---|---|
| 11 | GS-1 | 81:39 | scene_station_blur + closing_3 | Blurred station + most-closed vignette, no Phoenix |
| 12 | GS-2 | 81:57 | (pure black) | Black screen transition |
| 13 | GS-3 | 81:66 | scene_station_blur + closing_3 | Blurred station reappears, no Phoenix |
| 14 | GS-4 | 81:75 | **gs4_bg.png** (composite) | station + closing_1 vignette + Phoenix |
| 15 | GS-5 | 36:49 | **gs5_bg.png** (composite) | station full view + Phoenix fully visible |
| 16 | GS-6 | 72:67 | **gs_dialog_bg.png** (composite) | Dialog box idle, Phoenix mouth closed |
| 17 | GS-7 | 72:149 | **gs_dialog_speak_bg.png** (composite) | Dialog box speaking, Phoenix mouth open |
| 18 | GS-8 | 72:180 | **gs_dialog_bg.png** (composite) | Dialog box idle, Phoenix mouth closed |

**Composite export notes**: GS-4/5/6/7/8 are each exported from the Figma frame as a whole 2048×1152 PNG — background + vignette + Phoenix all baked in. Rendered at `backgroundScale: 0.5` onto the 1024×576 game canvas. Text is overlaid via HTML overlay with CSS percentage coordinates mapped to Figma positions.

---

### Sequence 3 — Bar-Intro Sequence ✅ Implemented

Four-frame guide shown after the player enters the bar, also using Figma composite export.

| Code index | Figma Frame | node-id | Asset | Notes |
|---|---|---|---|---|
| 19 | bar-intro-1 | 71:12 | **bar_intro_1_bg.png** (composite) | Full bar view, no dialog box |
| 20 | bar-intro-2 | 81:160 | **bar_dialog_bg.png** (composite) | Dialog box idle, Phoenix mouth closed |
| 21 | bar-intro-3 | 82:2 | **bar_dialog_speak_bg.png** (composite) | Dialog box speaking, Phoenix mouth open |
| 22 | bar-intro-4 | 82:20 | **bar_dialog_bg.png** (composite) | Dialog box idle, Phoenix mouth closed |

After index 22 ends → `k.go("bar")`, entering the normal bar interaction state.

---

### Sequence 4 — Main Bar Scene ✅ Implemented

> **Architecture**: The bar scene has been migrated from Kaplay sprite rendering to a pure HTML layer (`#bar-layer > #bar-scale-root`), using the Figma 2048×1152 coordinate system with `transform:scale` for unified scaling. Kaplay is retained only for the intro/GS/bar-intro sequences.

| Element | Figma Design | Current Code Status |
|---|---|---|
| Background | home.png fullscreen | ✅ Implemented |
| Phoenix sprite | Left-center, idle / shake poses | ✅ 2 frames active (idle/idle_blink); shake/shake_talk assets exist but not wired into phoenixSpritePaths |
| 6 bottles | Arranged on the bar counter, hover floats up | ✅ Implemented, order/position matches proto2 (tequila/gin/rum/vodka/whiskey/cointreau) |
| Speech Bubble | Upper-left area, semi-transparent, SVG tail | ✅ Implemented, proto2 coordinates, typewriter effect |
| Chat Panel | Bottom input + send button | ✅ Implemented, glassmorphism style matches proto2 |
| Quick Bubble | Right-side pill prompt words | ✅ Implemented — dynamic multi-pill driven by `suggestions` array from server |
| Light flicker | Slight random opacity variation | ✅ Implemented (requestAnimationFrame) |

---

### Sequence 5 — Mixing Game Overlay

Overlaid on the bar scene; Phoenix sprite shrinks and stays on the left side.

| Element | Figma Details |
|---|---|
| Progress indicator | 5 heart icons (full/empty) in upper right — tracks lives, not question number |
| Question area | Large centered text: question text + Phoenix sarcastic subtitle |
| Options | 3 buttons, stacked vertically; correct = green highlight, wrong = red |
| Navigation | Auto-advances after 1500ms — no manual Next button |
| Result page | Score (`X/5`) + heart display + Phoenix tiered comment + `>Back<` `>Re-Start<` |

✅ **Implemented** — all details confirmed in mixing-game.js.

---

## II. Phoenix Animation Frames (6 States, Assets Delivered)

| State | File Path | Current Code |
|---|---|---|
| idle | docs/assets/Character/phoenix_idle.png | ✅ Default idle |
| idle_blink | docs/assets/Character/phoenix_idle_blink.png | ✅ Blink timer (triggers randomly every 4–6s, 120ms) |
| idle_talk | docs/assets/Character/phoenix_idle_talk.png | 🔲 Asset exists, not wired into phoenixSpritePaths |
| shake | docs/assets/Character/phoenix_shake.png | 🔲 Asset exists, not wired into phoenixSpritePaths |
| shake_blink | docs/assets/Character/phoenix_shake_blink.png | 🔲 Asset exists, not wired into phoenixSpritePaths |
| shake_talk | docs/assets/Character/phoenix_shake_talk.png | 🔲 Asset exists, not wired into phoenixSpritePaths |

**Note**: After the bar scene architecture change, state switching is done via `img.src` swap (using the `phoenixSpritePaths` map) — `loadSprite` from Kaplay is no longer used.

---

## III. Phased Implementation Plan

| Phase | Content | Asset Dependencies | Status |
|---|---|---|---|
| P1 | Intro narrative sequence + GS sequence + Bar-Intro sequence (all 23 frames, click to advance) | Figma composite exports | ✅ Done |
| P2 | Phoenix 6-frame animation integration (blink / talk state logic) | Already available | ✅ Done  |
| P3 | Chat UI style alignment (bar scene HTML layer, speech bubble + chat panel proto2 coordinates) | None | ✅ Done |
| P4 | Mixing Game full UI (3 options, progress icons, result page) | None | ✅ Done |
| P5 | Asset upgrade (replace Figma composite images with final pixel art versions) | ⏳ Waiting for delivering pixel backgrounds | ✅ Done |

---

## IV. Design Decisions — Resolved

| Question | Decision |
|---|---|
| Intro advance interaction | Click anywhere on canvas to advance ✅ |
| Implement all countdown frames (10 down to 1)? | Only Ten / Nine / Eight implemented (3 screens); remaining trimmed |
| Mixing Game question source (dynamic vs. preset) | Hardcoded COCKTAILS array in mixing-game.js; auto-generated per game ✅ |
| Precise dialog box dimensions and position | Calibrated against proto2 Figma coordinates ✅ |
| Exact behavior after bottle click (G5) | `emitBottleSignal(spirit)` → quick bubble pills injected; no dialog box shown ✅ |
