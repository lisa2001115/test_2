# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Phoenix's Bar** is a pixel art AI bar game. A player enters a bar, interacts with Phoenix (an AI bartender with a real person's personality), and gets cocktail recommendations through conversation. Built as a portfolio-level creative project.

## Commands

```bash
# Install Python dependencies
pip install -r requirements.txt

# Set API key — create .env with:
# OPENAI_API_KEY="your-key-here"

# Run the Flask backend
python server.py

# Frontend: open index.html directly in browser, or serve with:
python -m http.server 8080
```

## Architecture

Two-tier: a **Kaplay (Kaboom.js) frontend** renders the pixel art game, and a minimal **Flask backend** handles AI API calls. No framework on the frontend beyond Kaplay.

### Directory layout

```
index.html           # Entry point: canvas + HTML overlay containers
main.js              # Kaplay init, intro sequence, bar scene setup
chat.js              # Chat UI logic + Flask API calls + dialog overlays
mixing-game.js       # Mixing Game state machine, question generation, UI
style.css            # All overlay styles (pixel font, dark theme, mixing game)
server.py            # Flask backend — single /chat route
docs/
  README.md          # Docs index
  Action-Index.md    # All action items and dependency map
  project/           # Cocktail list (injected into system prompt) + worldbuilding
  design/            # Game design docs and Figma sync
  character/         # Phoenix character sheet and system prompt
  tech/              # Technical notes (Kaplay, etc.)
  assets/            # All pixel art assets (PNG sprites)
```

### Frontend (Kaplay)

Kaplay renders at 1024×576 (scale:2, crisp:true) — nearest-neighbor interpolation gives pixel art its crisp look.

Two scenes:
- `intro` — 23-frame narrative sequence (text + composite images, click to advance)
- `bar` — main interaction scene

The bar scene is **not rendered by Kaplay**. It is a pure HTML layer (`#bar-layer > #bar-scale-root`) using the Figma 2048×1152 coordinate system scaled via CSS `transform:scale`. Kaplay is only used for the intro/GS/bar-intro sequences. Bottles are HTML `<img>` elements with `addEventListener("click")`; Phoenix is an `<img>` whose `src` is swapped via `phoenixSpritePaths` for animation state changes.

### Frontend–backend bridge

The chat UI is an **HTML div overlay** on top of the Kaplay canvas (not drawn in canvas). JS connects the two layers:
- Bottle click (HTML img) → `emitBottleSignal(spirit)` + quick bubble pills; signal consumed silently on next send
- AI response received → `img.src` swap via `setPhoenixState()` for animation; `startMixingGame()` if `data.game` is set

### Backend (Flask)

Single route: `POST /chat`

```
Request:  { messages: [{role, content}, ...] }
Response: { reply: "...", game: null | "Cocktail Name", suggestions: ["...", ...] }
```

Maintains no server-side session state — full conversation history is sent from the client on each request. System prompt prepended server-side on every call. Server strips `[GAME:name]` markers and `SUGGEST:` lines from Phoenix's reply before returning.

### AI integration

- Model: Minimax (`MiniMax-Text-01`); falls back to OpenAI if `MINIMAX_API_KEY` is unset
- Pattern: system prompt (Phoenix character + cocktail list + game/suggest protocols) + full conversation history
- Phoenix's system prompt lives in `docs/character/Phoenix-Prompt.md`; cocktail data injected from `docs/project/Cocktail-List.md` at startup
- Phoenix appends `[GAME:name]` to trigger the Mixing Game and `SUGGEST: "..." | "..."` for quick bubble pills — both stripped server-side
- Error handling: on API failure, return a Phoenix-appropriate cold one-liner

### Key constraints

- Desktop-first (1280px+); no auth; no persistence between sessions
- AI response target: under 10 seconds
- Kaplay `crisp: true` — never disable, it maintains pixel art rendering
- API key never committed — use `.env` file (gitignored)
