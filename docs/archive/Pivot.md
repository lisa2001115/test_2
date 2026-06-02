# Project Pivot — Pixel Art AI Bar

> Last updated: 2026-05-29 · Status: skeleton complete, visual polish + Mixing Game phase

---

## Project Status

| Item | Details |
|---|---|
| **Team** | Lisa (Developer + Designer) |
| **Deadline** | 2026-06-02 Monday afternoon |
| **Assignment type** | Vibe Coding exercise, no domain/technical restrictions |
| **Next steps** | Continue polishing into a formal portfolio piece after submission |

---

## Core Concept

A pixel art AI bar game. The player, in the haze of anesthesia before cybernetic surgery, steps into an unnamed bar and talks with AI bartender **Phoenix** (cold, sharp-tongued, modeled after a real friend), and receives a personalized cocktail recommendation. Interactive bottles in the scene serve as conversation shortcuts. Phoenix will initiate a Mixing Game challenge at the right moment.

Full world-building lore in `docs/project/Worldbuilding.md`.

---

## Tech Stack (finalized)

| Layer | Technology |
|---|---|
| Game rendering | **Kaplay** (community-maintained Kaboom.js fork), 1024×576 internal resolution, crisp:true |
| Backend | **Flask** + **Gunicorn** (production), single route `/chat` |
| AI | **Minimax API** (OpenAI-compatible), wrapped in PhoenixAI harness |
| Deployment | **Docker** → personal cloud server + personal domain, nginx reverse proxy |

---

## Design Assets (current version, stored in `docs/assets/`)

| File | Contents | Status |
|---|---|---|
| `splash.png` | Entrance screen (dark gothic style, with START/QUIT) | reference |
| `home.png` | Main bar scene (aquarium + Phoenix + bar counter) | reference |
| `browse.png` | Dark bar scene (usage TBD) | reference |
| `standing.png` | Phoenix standing / idle sprite | reference |
| `shake_1.png` | Phoenix shaking animation frame | reference |
| `Gin/Rum/Whiskey/Vodka/Tequila/Brandy/Cointreau.png` | 7 bottle sprites | reference |

---

## Interaction Model (v2 — finalized)

Phoenix-led, no fixed path. The player converses freely; Phoenix decides when to recommend and when to start the Mixing Game.
Bottle clicks = conversation context shortcuts, not standalone features.

Full flow in `docs/design/Flow-v2.md`.

---

## Practical Needs (all covered)

1. **Recipe discovery** → Phoenix provides recipes in conversation
2. **AI recommendation** → Phoenix recommends based on mood/taste/clicked bottle
3. **Step-by-step guidance** → Phoenix teaches mixing in conversation; Mixing Game is the gamified version
4. **Web accessible** → opens directly in browser

---

## Animation Priority

### Tier 1 (completed)
- ✅ Typewriter effect
- ✅ Light flicker (dimmer onUpdate)
- ✅ Bottle hover float feedback

### Tier 2 (pending Lisa's asset delivery)
- 🔲 Phoenix blink animation (`phoenix_blink.png`)
- 🔲 Phoenix talking animation (`phoenix_talk.png`)

### Tier 3 (if time allows)
- Scene transition fade in/out
- Aquarium fish animation
