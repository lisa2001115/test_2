# Lisa's Working Notes — Phoenix's Bar

> Internal reference document — system architecture + open decisions checklist  
> Last updated: 2026-05-29

---

## I. System Architecture Overview

### Phoenix AI Harness (server.py)

**On startup (one-time):**
```
Read Phoenix-Prompt.md → use regex to extract plain text inside the ``` code block
Read Cocktail-List.md → replace [INJECT...] placeholders in the prompt
Append GAME TRIGGER PROTOCOL → tells the AI how to append [GAME:cocktail_name]

Final system_message = personality + worldbuilding + 31 recipes + trigger protocol
```

**On each request:**
```
POST /chat { messages: [...] }
    → _clean_messages()     filter invalid input
    → _is_opening()         empty message → return "Welcome." directly, skip API call
    → call Minimax API      system_message + clean_messages
    → _strip_game_marker()  detect [GAME:xxx], strip it and return separately

Response: { reply: "...", game: null | "Whiskey Sour" }
```

**Error handling:** If the API goes down → return a Phoenix-style fallback line. Never throws a 500.

**Note:** `max_tokens=260` is sufficient for now. If Phoenix starts getting cut off, increase to 400.

---

### Canvas and Chat Box Relationship

```
<canvas> (drawn by Kaplay)
    ↑ position: fixed, fullscreen
<div id="ui-layer"> (HTML layered on top)
    ↑ position: absolute; pointer-events: none (passes clicks through to canvas)
    ↳ #chat-overlay (pointer-events: auto, accepts input)
    ↳ #game-overlay (shown during Mixing Game)
```

**Key point: Kaplay has no awareness of the chat box.** The two layers communicate via `window` globals:

| Direction | Function | Purpose |
|---|---|---|
| Kaplay → chat.js | `window.injectBottleContext(spirit)` | Triggered on bottle click; chat.js sends message to Flask |
| chat.js → Kaplay | `window.setPhoenixState("idle"\|"shake")` | Switch Phoenix animation state |
| Kaplay → chat.js | `window.onBarSceneReady()` | Bar scene entered; chat.js triggers opening line |

**Why the chat box isn't drawn on the canvas:** Text input, cursor, scrolling, and line wrapping would all need to be hand-built inside canvas — prohibitively expensive. HTML overlay is the standard approach, not a compromise.

---

## II. Decision Map

### Core Principle
**Give constraints + problem statement.** Design comes from there; implementation follows.

---

### G2 — Entrance Screen Interaction Details

**Current state:** splash.png already has START/QUIT as image graphics. Codex placed semi-transparent rectangles on top to detect clicks. Whether these align precisely — not verified.

**Technical constraint:** Kaplay sprites have no native click area; requires `area()` component or transparent overlay for detection.

**3 questions to confirm:**
1. Keep or remove the semi-transparent rectangles? (They are currently part of the UI)
2. Does the entrance screen have animation? (Tentacles, lighting, rain — all present in the image, currently static)
3. Is the START → bar transition instant or does it have a transition effect?

---

### G3 — Bar Scene Interaction Map

**Current state (important):**
```
Layer 3: 7 individual bottle sprites (interactive) ← positions are estimates, not visually calibrated
Layer 2: Phoenix character art (interactive)
Layer 1: home.png background ← also has bottles painted in (not interactive)
```

Independent sprites are overlaid on the bottles in the background image — if misaligned, two offset layers of bottles will be visible.

**Technical constraint:** Coordinates can only be adjusted by running the game and eyeballing it — no other method. Alignment is visual calibration, not a design decision.

**To do:**

*Visual calibration (adjust with game running, ~30 minutes):*
- Are the 7 bottle positions aligned with the bottles painted in home.png?

*Design decisions:*
- What other elements in home.png should be interactive?
  - Chalkboard menu (MENU text on the right side)
  - Menu board in the upper right
  - Aquarium / fish tank
  - Phoenix herself
- What visual feedback should a bottle click give, beyond injecting context?

---

### G4 — Chat UI

**Technical constraints:**
- The chat box is an HTML `<div>`, not drawn on canvas
- Any CSS can be used — border, background, font, animation
- Current: bottom-right corner, 360px wide, message area max 240px tall, font ARCADECLASSIC

**Design needed:**
- Visual distinction between user messages vs. Phoenix messages
- Style for the input field and send button
- Overall border / background treatment

**Deliverable format:** Reference image or CSS spec; implementation handled against that.

---

### G6 — Recipe Presentation

**Current state:** Not implemented at all — when Phoenix recommends a drink, the recipe is just chat text.

**Three options:**
- **A. Plain text** (zero effort; long recipes are tiring to read)
- **B. Styled card in chat** (chat.js detects recipe message, renders special DOM + CSS)
- **C. In-scene prop** (Kaplay renders it; high risk before deadline)

**Recommendation:** Use A before deadline, upgrade to B afterward. Pending confirmation.

---

### browse.png Purpose

**What it is:** A darkened version of home.png — same composition, overall dimmed.

**Most logical use:** Switch to this scene when the Mixing Game triggers — signals "the atmosphere has shifted, the test begins."

**Technically:** browse.png is already loadSprite'd into Kaplay; can switch to it any time.

**Needs confirmation:** Is this the intended design use.

---

### G8 — Mixing Game UI

**Current state:** `#game-overlay` div exists with placeholder content; no actual logic.

**4 states that need design:**

| State | Content |
|---|---|
| Game in progress | Question + 4 options + progress bar (1/5) |
| Immediate feedback | Highlight correct / wrong answer |
| End — success (≥4/5) | Phoenix nods in silence |
| End — failure (<4/5) | Phoenix's most cutting line |

**Technical constraints:**
- Entirely HTML/CSS over canvas — full design latitude
- If browse.png is used as background, canvas needs a scene switch
- Phoenix's state during the game is undecided — is she still in the scene?

**Deliverable:** Visual mockups for all 4 states (highest workload — needs to be received earliest).

---

## III. Work Agenda

In priority order:

1. **Confirm browse.png purpose** (one question, 30 seconds)
2. **G2 entrance screen — 3 questions** (5 minutes)
3. **G3 bottle position calibration** (adjust with game running, 30 minutes)
4. **G3 other interactive elements** (decide what is clickable)
5. **G4 chat box design** (produce design, implement in CSS)
6. **G8 Mixing Game UI design** (produce design, done by Saturday at latest)
7. **G6 recipe presentation** (recommend plain text first, pending confirmation)
8. **Confirm deadline** (Monday afternoon)
