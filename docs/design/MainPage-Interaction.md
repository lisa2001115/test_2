# Main Page — Interaction Design

> Last updated: 2026-06-01  
> Scope: Bar scene UI layout + 3 AI communication interfaces + bottle signal design

---

## I. Page Layout (Figma 2048×1152 Coordinate Space)

```
┌──────────────────────────────────────────────────────────────┐
│                                                               │
│  [Phoenix]  ╔═══════════════════════════════════════╗        │
│  417,397    ║  Speech Bubble — Phoenix reply         ║        │
│  248×718    ║  left:661  top:397  width:945  h:124  ║        │
│             ╚═══════════════════════════════════════╝        │
│                                                               │
│  ── bar counter (top:803) ────────────────────────────────── │
│  🍶Tequila  🍸Gin  🍺Rum  🍶Vodka  🥃Whiskey  ✨Cointreau  │
│  780,636    906    1029   1154     1276        1400           │
│                                                               │
│              [ pill3 ][ pill2 ][ pill1 ]  ← top:863, x=1932 │
│  ┌ chat panel (141,930 · 1792×179) ──────────────────────┐  │
│  │  Say Something to Phoenix...                   [  →  ] │  │
│  │  input: 175,950 · w:1265                       x=1879  │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

Phoenix sprite: `phoenix_idle.png` 600×900, rendered at 248×718 within the 2048 space (object-cover).  
Coordinate system: the entire scene scales via `transform: scale(Math.min(vw/2048, vh/1152))`; all coordinates are original Figma values.

---

## II. 3 AI Communication Interfaces

### ① User Text Input

| Item | Value |
|---|---|
| Trigger | Type in the bottom input + Enter / click the → button |
| Processing | Extract pendingBottleSignal (if any), append as context, clear signal |
| Send | `POST /chat { messages: [..., { role:"user", content }] }` |
| Reply | Write to Speech Bubble; update Quick Bubble pills (see ②) |

---

### ② Quick Bubble Prompts

#### Layout

- **Count**: 1–3 dynamic pills, changes with state
- **Container**: right-aligned, right edge fixed at x=1932 (`right: 116px`), top: 863
- **Direction**: `flex-direction: row-reverse`, new pills extend from right to left
- **Size**: height 48px, width auto-expands to fit text (`padding: 0 24px`)
- **Spacing**: gap 12px between pills

#### Content Source (Two Logic Paths)

| When Triggered | Source | Notes |
|---|---|---|
| On bottle click | Predefined (hardcoded) | AI hasn't responded yet — show suggestions for that bottle immediately |
| After each Phoenix reply | AI-generated (parsed from reply) | Replaces all current pills |

**Predefined bottle suggestions:**

| Bottle | Suggestion 1 | Suggestion 2 |
|---|---|---|
| tequila | "Make me a Margarita" | "What mixes with tequila?" |
| gin | "Make me a G&T" | "Gin cocktail ideas?" |
| rum | "Make me a Mojito" | "What's good with rum?" |
| vodka | "Moscow Mule?" | "Vodka cocktails?" |
| whiskey | "Old Fashioned please" | "Best whiskey drink?" |
| cointreau | "What can I make with this?" | "Cointreau cocktail?" |

#### Interaction Behavior

1. **Click a pill** → automatically sends that text (as a user message, also consumes pendingBottleSignal)
2. **The clicked pill** → immediately removed from the DOM (only that pill disappears)
3. **Remaining pills** → enter disabled state (visually grayed out, not clickable), wait for Phoenix's reply
4. **Phoenix reply arrives** → the entire pill group is replaced with AI-generated new suggestions

#### State Machine

| State | Pills Display | Interactive | Transition Trigger |
|---|---|---|---|
| **empty** | None (not shown) | — | Initial state; when AI reply contains no suggestions |
| **active** | 1–3 pills | ✅ Clickable | Phoenix reply arrives (with suggestions); bottle click |
| **disabled** | 1–3 pills (grayed out) | ❌ Not clickable | Any message sent (user input or pill click) |

State flow:
```
initial → empty
empty → active    [Phoenix first reply, with suggestions]
active → active   [bottle click, immediately replace with predefined suggestions, no send]
active → disabled [pill click / user send]
disabled → active [Phoenix reply, with suggestions]
disabled → empty  [Phoenix reply, no suggestions (parse failed or AI did not output)]
```

---

### ③ Phoenix Reply Display

| Item | Value |
|---|---|
| Position | Speech Bubble, `left:661 top:397 width:945 height:124` |
| Content | Latest Phoenix reply only (no scroll history), typewriter character-by-character effect |
| Thinking | Shows `...` |

---

## III. Bottle Signal Interface

### Design Principles

- Bottle click **only emits a signal + updates Quick Bubble** — does not directly trigger an AI call
- Signal is **one-shot**: automatically cleared after being consumed (with the next send)
- **Single signal**: later clicks override earlier ones; at most one pending signal at a time

### Interface Definition

```js
// Current pending signal (null = no signal)
let pendingBottleSignal = null;  // { spirit: "gin" } | null

// Called when a bottle is clicked (main.js)
function emitBottleSignal(spirit) {
  pendingBottleSignal = { spirit };
  window.setQuickBubbles(bottleSuggestions[spirit] || []);
}

// Called before sending a message — extracts and clears the signal (chat.js)
function consumeBottleSignal() {
  const signal = pendingBottleSignal;
  pendingBottleSignal = null;
  return signal;  // { spirit: "gin" } or null
}
```

### Consumption Example (when sending a message)

```js
function sendToAI(userText) {
  const signal = consumeBottleSignal();
  const content = signal
    ? `[User is looking at the ${signal.spirit}]\n${userText}`
    : userText;
  // POST /chat { messages: [..., { role:"user", content }] }
}
```

---

## IV. Server Protocol (API Changes)

### Phoenix Reply Format Convention

Add the following instruction at the end of Phoenix's system prompt:

```
After each reply, on a new line append 1–3 conversation suggestion words, strictly using the following format (no multiple lines, no omitting quotes):
SUGGEST: "suggestion1" | "suggestion2" | "suggestion3"
Each suggestion should be no more than 5 words, in natural English, consistent with Phoenix's personality.
```

### server.py Parsing Logic

```python
import re

SUGGEST_RE = re.compile(r'\nSUGGEST:\s*(.+)$', re.MULTILINE)

def parse_reply(raw: str):
    match = SUGGEST_RE.search(raw)
    if match:
        parts = [s.strip().strip('"') for s in match.group(1).split('|')]
        suggestions = [p for p in parts if p][:3]
        reply = raw[:match.start()].strip()
    else:
        suggestions = []
        reply = raw.strip()
    return reply, suggestions
```

### API Response Schema (after change)

```json
{
  "reply": "Phoenix's actual reply text",
  "suggestions": ["suggestion1", "suggestion2", "suggestion3"]
}
```

- When `suggestions` is an empty array, the frontend clears all pills (no pills shown)
- `suggestions` takes at most the first 3 items; extras are discarded

---

## V. Complete Data Flow

```
User clicks a bottle
    └─ emitBottleSignal(spirit)
         └─ pendingBottleSignal = { spirit }
         └─ setQuickBubbles(bottleSuggestions[spirit])  → pills updated to predefined suggestions

User types text + sends  ──OR──  Quick Bubble pill click (auto-send)
    └─ clicked pill immediately removed from DOM (if from pill click)
    └─ remaining pills → disabled state
    └─ consumeBottleSignal()  → extract signal, clear it
    └─ construct content (with signal context or plain text)
    └─ POST /chat { messages: [...] }
    └─ waiting for reply
         └─ Speech Bubble shows "..."
         └─ Phoenix sprite → shake
         └─ reply received
              └─ server.py parses SUGGEST line, strips it, returns { reply, suggestions }
              └─ Speech Bubble updates, typewriter effect
              └─ Phoenix sprite → shake_talk → idle
              └─ setQuickBubbles(suggestions)  → entire pill group replaced
```

---

## VI. Current Implementation Status

> **Architecture note**: The bar scene has been migrated from Kaplay sprite rendering to a pure HTML layer (`#bar-layer > #bar-scale-root`), using the 2048×1152 coordinate system with `transform:scale` for unified scaling. Kaplay is retained only for the intro/GS/bar-intro sequences.

| Module | Status | Notes |
|---|---|---|
| Speech Bubble | ✅ Implemented | 2048px coordinates, SVG tail, typewriter effect |
| Chat Panel (user input) | ✅ Implemented | 2048px coordinates, glassmorphism, bottle signal integrated |
| Bottle signal interface | ✅ Implemented | 6 bottle positions match proto2, emitBottleSignal / consumeBottleSignal |
| Quick Bubble | ✅ Implemented | Dynamic multi-pill, state machine (disabled during isSending), click-to-inject; driven by `suggestions` array from server |
| server.py SUGGEST parsing | ✅ Implemented | SUGGEST_RE strips line from display text, parses quoted pills; `suggestions` field in `/chat` response |
| Phoenix Prompt update | ✅ Implemented | SUGGESTION OUTPUT section in Phoenix-Prompt.md + suggest_protocol appended in PhoenixAI.__init__ |
| AI communication core | ✅ Implemented | `POST /chat`, full conversation history |
