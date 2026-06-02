# Tech Notes — Kaplay (Kaboom.js)

> Applies to: Kaplay (a community-maintained fork of Kaboom.js — fully API-compatible)

---

## Why Kaplay Instead of HTML div + PNG

The correct way to render a pixel art game: draw everything on a unified low-resolution canvas, then scale the whole thing up to screen size using nearest-neighbor interpolation.

CSS positioning uses floating-point coordinates (e.g. `left: 142.7px`) — when multiple elements are each scaled individually, you get **sub-pixel rendering**, where pixel edges show semi-transparent transitions that destroy the pixel art look. Kaplay's Canvas pipeline draws everything on a single internal low-resolution canvas and scales it up as one unit, which eliminates this problem at the root.

---

## Core Mental Model

```
Scene
  └── Game Object
        └── Component  ← determines what this object can do
```

- **Scene** — equivalent to a page or level. We have: `entrance`, `bar`
- **Game Object** — every element in a scene (background, character, bottles, lighting…)
- **Component** — a capability tag attached to a Game Object

---

## Pixel Art Initialization (Critical Config)

```javascript
kaboom({
  width: 480,             // internal resolution width
  height: 270,            // internal resolution height (16:9)
  scale: 3,               // scale up 3× → actual display size 1440×810
  crisp: true,            // nearest-neighbor — keeps hard pixel edges ← most important
  background: [18, 15, 13],
})
```

`crisp: true` = everything rendered at 480×270, scaled up ×3, zero interpolation blur throughout.  
The actual `scale` value is determined based on Lisa's asset sizes and the target screen resolution.

---

## Quick API Reference

### Loading assets (run before all scenes)
```javascript
loadSprite("entrance", "docs/pics/Entrance.png")
loadSprite("bar",      "docs/pics/bar.png")
loadSprite("phoenix",  "docs/pics/Figure-Phx.png")
loadSprite("gin",      "docs/pics/Gin.png")
loadSprite("rum",      "docs/pics/Rum.png")
loadSprite("whisky",   "docs/pics/Whisky.png")
loadSprite("vodka",    "docs/pics/Vodka.png")
loadSprite("tequila",  "docs/pics/Tequila.png")
loadSprite("brandy",   "docs/pics/Brandy.png")
```

### Defining & starting scenes
```javascript
scene("entrance", () => { /* ... */ })
scene("bar",      () => { /* ... */ })

go("entrance")  // start from the entrance screen
```

### Adding things to a scene
```javascript
// Background image
add([ sprite("bar"), pos(0, 0) ])

// Phoenix portrait (clickable)
const phx = add([
  sprite("phoenix"),
  pos(80, 60),
  scale(0.5),
  area(),       // area() is required for click / hover detection
])

// Gin bottle
const gin = add([
  sprite("gin"),
  pos(200, 180),
  scale(0.3),
  area(),
  "bottle",     // tag — makes it easy to handle all bottles at once
])
```

### Interaction events
```javascript
gin.onClick(() => { injectToChat("gin") })
gin.onHover(() => { gin.scale = vec2(0.32) })     // slight scale-up on hover

startBtn.onClick(() => { go("bar") })              // scene transition
```

### Common components at a glance
| Component | Purpose |
|---|---|
| `sprite("key")` | Display a loaded image |
| `pos(x, y)` | Set position |
| `scale(n)` | Scale (number or `vec2(x,y)`) |
| `area()` | Enable click / collision detection |
| `opacity(n)` | Opacity (0–1) |
| `anchor("center")` | Set anchor point |
| `z(n)` | Layer order (higher = on top) |

---

## Handling the Chat UI

**Conclusion: Kaboom canvas renders the game scene; HTML div handles the chat box; JS connects the two.**

Implementing a text input field inside a canvas means manually handling cursor, line breaks, and keyboard events — the cost is high.  
Using an HTML overlay is standard practice for web games:

```
┌─────────────────────────────────┐
│  Kaboom canvas (pixel art scene) │
│  ┌───────────────────────────┐  │
│  │  HTML div overlay (chat)  │  │  ← position: absolute; z-index above canvas
│  │  [Phoenix dialogue]       │  │
│  │  [User input field]       │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

**Kaboom → HTML communication**: clicking a bottle calls a JS function that injects a message  
**HTML → Kaboom communication**: when an AI reply is received, it triggers a Kaboom animation (Phoenix switches to talking frame)

---

## Recommended File Structure

```
index.html     # canvas + HTML overlay container
main.js        # Kaboom init, scene definitions, sprite interactions
chat.js        # chat UI logic + Flask API calls
style.css      # chat box styles (pixel font, dark theme)
server.py      # Flask, /chat route
docs/pics/     # all of Lisa's assets
```

---

## To Be Confirmed

- [ ] Internal render resolution: determined by Lisa's actual asset dimensions (recommended: 480×270 or 320×180)
- [ ] `scale` value: calculated from target screen size and internal resolution
- [ ] Additional Phoenix frames: blink frame + talking frame (once provided by Lisa, load via `loadSpriteAtlas` or multi-image switching)
