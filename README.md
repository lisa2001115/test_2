# Hangover GPT

A pixel art AI bar game. The player steps into a nameless bar during the haze of anesthesia before cybernetic surgery, and talks with Phoenix — a cold, sharp-tongued AI bartender — to receive a personalized cocktail. Built as a portfolio project.

**Live:** [bar.chaostudio.org](https://bar.chaostudio.org)

---

## What It Does

- The player enters a pixel art bar and chats freely with Phoenix (an AI character modeled after a real person)
- Phoenix recommends cocktails based on the conversation and the player's mood/preferences
- Clicking a bottle injects context into the chat ("You're looking at the gin.")
- Phoenix decides when to challenge the player with a **Mixing Game** — a 5-question quiz on cocktail steps
- The Mixing Game tracks hearts (5 max); Phoenix's end comment depends on the score

---

## Tech Stack

| Layer | Technology |
|---|---|
| Game rendering | **Kaplay** (Kaboom.js community fork) — pixel art canvas |
| Frontend | Vanilla HTML / CSS / JS — no framework |
| Backend | **Flask** + **Gunicorn** (production), single `/chat` route |
| AI | **Minimax API** (OpenAI-compatible), wrapped in `PhoenixAI` harness |
| Deployment | **Docker** + **Caddy** reverse proxy, personal cloud server |

---

## Project Structure

```
index.html          Entry point — Kaplay canvas + HTML overlay containers
main.js             Kaplay init, intro/GS/bar-intro sequences, scene logic
chat.js             Chat UI, Flask API calls, bottle signal handling, quick bubbles
mixing-game.js      Mixing Game logic — question generation, state machine, UI
style.css           All styles (pixel font, chat panel, mixing game, animations)
server.py           Flask backend — PhoenixAI harness, /chat route
data/
  recipes.json      Cocktail recipe store (reference; Cocktail-List.md is the AI source)
docs/
  kaplay.js         Kaplay library (local copy)
  assets/           All pixel art assets (PNG sprites)
    BG/             Background scenes (scene_bar_overview.png, scene_bar.png, etc.)
    Character/      Phoenix sprite frames (phoenix_idle/blink/talk/shake/shake_talk.png)
    Alcohol/        Bottle sprites (gin/rum/vodka/whiskey/tequila/cointreau.png)
    UI/             UI elements (talk_UI_1.png, mixing_game_question_background.png, etc.)
  character/
    Phoenix-Prompt.md   Full system prompt (injected at server startup)
  project/
    Cocktail-List.md    31 cocktails with steps (injected into Phoenix's system prompt)
```

---

## Local Setup

### Prerequisites

- Python 3.10+
- A [Minimax API key](https://www.minimaxi.com/) — or any OpenAI-compatible endpoint

### Install

```bash
pip install -r requirements.txt
```

### Configure API Key

Copy `.env.example` to `.env` and fill in your key:

```bash
cp .env.example .env
```

`.env` contents:

```
MINIMAX_API_KEY=your-key-here
MINIMAX_BASE_URL=https://api.minimax.chat/v1
MINIMAX_MODEL=MiniMax-Text-01
```

> `.env` is gitignored. Never commit it.

### Run

```bash
python server.py
```

Then open `http://localhost:5000` in your browser. Flask serves `index.html` and all static files directly — no separate frontend server needed.

---

## How the Backend Works

`server.py` contains a single class `PhoenixAI` and a single route `POST /chat`.

**On startup**, `PhoenixAI.__init__` builds the system message once:
1. Reads `docs/character/Phoenix-Prompt.md` and extracts the content inside the ` ``` ` code fence
2. Reads `docs/project/Cocktail-List.md` and injects it at the `[INJECT...]` placeholder
3. Appends the **Game Trigger Protocol** (tells Phoenix exactly when and how to output `[GAME:Cocktail Name]`)
4. Appends the **Suggestion Output Protocol** (tells Phoenix to end every reply with `SUGGEST: "..." | "..." | "..."`)

**On each request**, `POST /chat` receives `{ messages: [{role, content}, ...] }`:
- Full conversation history is sent from the client every time — no server-side session state
- Empty/`__init__` message → returns `"Welcome."` without calling the API
- Otherwise calls Minimax, then strips the `[GAME:]` marker and `SUGGEST:` line before returning

**Response shape:**

```json
{
  "reply": "Phoenix's spoken text",
  "game": "Whiskey Sour",
  "suggestions": ["What's in it?", "Make it stronger", "Surprise me"]
}
```

`game` is `null` for normal replies. When non-null, the frontend launches the Mixing Game.

**Error handling:** any API failure returns a Phoenix-style fallback line — the endpoint never returns a 500.

---

## How the Frontend Works

### Two rendering systems

**Kaplay canvas** handles: the intro narrative sequence, the GS (street greeting) sequence, and the bar-intro sequence — all frame-by-frame click-to-advance scenes.

**HTML `#bar-layer`** handles: the main bar scene — background image, Phoenix sprite, bottles, speech bubble, chat panel, quick bubbles, and the Mixing Game overlay. All positioned in a **2048×1152 coordinate space** scaled uniformly via `transform: scale(Math.min(vw/2048, vh/1152))`.

The two systems hand off at `k.go("bar")` → `window.onBarSceneReady()`.

### Communication between layers

| Direction | Function | Purpose |
|---|---|---|
| Kaplay → chat.js | `window.onBarSceneReady()` | Bar scene entered; triggers opening "Welcome." |
| Kaplay → chat.js | `window.emitBottleSignal(spirit)` | Bottle clicked; updates quick bubbles + sets pending signal |
| chat.js → Kaplay | `window.setPhoenixState(state)` | Switches Phoenix sprite (`idle / idle_blink / shake / shake_talk`) |
| chat.js → mixing-game.js | `window.startMixingGame(cocktailName)` | Launches Mixing Game |

### Bottle signal

Bottle clicks don't fire API calls directly. They set a `pendingBottleSignal` that is consumed (and cleared) on the next message send, prepending `[User is looking at the {spirit}]` to the message content.

### Quick bubbles

After every Phoenix reply, `SUGGEST:` suggestions replace the current pill set. On bottle click, hardcoded per-spirit suggestions appear immediately (before Phoenix responds). Pills go `disabled` while a request is in flight.

### Mixing Game

Triggered by `data.game !== null` in the `/chat` response. `mixing-game.js` generates 5 questions from the cocktail's recipe (3 question types: base spirit identification, step content, preparation method). Hearts track incorrect answers. Phoenix's end comment is determined by remaining hearts (0–5 tiers, all already written as English strings in `mixing-game.js`).

---

## Phoenix Animation States

Phoenix sprite swap is handled by `setPhoenixState()` in `main.js`:

| State | File | Trigger |
|---|---|---|
| `idle` | `phoenix_idle.png` | Default / after reply finishes |
| `idle_blink` | `phoenix_idle_blink.png` | Random timer (4–6s, 120ms) |
| `shake` | `phoenix_shake.png` | While waiting for API response |
| `shake_talk` | `phoenix_shake_talk.png` | While typewriter is running |

---

## Deployment

### Docker (production)

```bash
# Build and start
docker compose up -d --build

# Requires .env with MINIMAX_API_KEY set
```

The `Dockerfile` runs Flask under Gunicorn (2 workers, 60s timeout) on port 5000, bound to `127.0.0.1` only.

**Caddy** (`Caddyfile`) handles HTTPS termination and reverse-proxies to Flask. Static assets (everything except `/chat`) are served directly by Flask's `static_files` route from the project directory.

### Environment variables

| Variable | Default | Description |
|---|---|---|
| `MINIMAX_API_KEY` | — | Required. Minimax (or OpenAI-compatible) API key |
| `MINIMAX_BASE_URL` | `https://api.minimax.chat/v1` | API base URL |
| `MINIMAX_MODEL` | `MiniMax-Text-01` | Model name |
| `ALLOWED_ORIGIN` | `*` | CORS allowed origin for `/chat` |
| `PORT` | `5000` | Port for local `python server.py` |

---

## Design & Documentation

Full project docs are in [`docs/`](docs/README.md):

- [Game flow](docs/design/Flow-v2.md) — how Phoenix leads the session
- [Phoenix system prompt](docs/character/Phoenix-Prompt.md) — character + game trigger protocol
- [Mixing Game spec](docs/design/MixingGame-Design.md) — screen layouts, question generation, scoring
- [Main page interaction](docs/design/MainPage-Interaction.md) — bar scene UI, bottle signals, quick bubbles
- [Figma sync](docs/design/Figma-Sync.md) — design reference and asset inventory
- [Cocktail list](docs/project/Cocktail-List.md) — 31 cocktails with full steps (Phoenix's knowledge base)

---

## License

Created as part of TECHIN 510 at the Global Innovation Exchange (GIX), University of Washington.