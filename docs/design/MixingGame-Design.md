# Mixing Game — Design Spec

> Last updated: 2026-06-01  
> Status: ✅ Implemented (T19 done — mixing-game.js)

---

## I. Full Flow

```
Bar scene
  └─ Phoenix outputs [GAME:Cocktail Name]
       └─ server.py parses → { game: "Whiskey Sour" }
            └─ chat.js calls window.startMixingGame("Whiskey Sour")
                 └─ [Intro screen]
                      └─ Click arrow
                           └─ [Quiz screen × 5 questions]
                                └─ [Result screen]
                                     ├─ >Back<    → return to bar scene, continue conversation
                                     └─ >Re-Start< → restart with the same cocktail
```

---

## II. Three Screens

### Screen 1 — Intro (Challenge Trigger)

Overlaid on the bar scene, does not replace the background.

| Element | Position (2048 coordinates) | Content |
|---|---|---|
| Dark overlay | inset:0, rgba(0,0,0,0.45) | Darkens the bar scene |
| Dialog box background | left:265, top:728, w:1767, h:406 | SVG border shape (from proto) |
| Speaker name | left:564, top:767 | "Phoenix" |
| Challenge line | left:654, top:895 | `"Think you can make a {cocktailName}?"` |
| Navigation arrow | left:1970, top:1082, w:36, h:25 | Click → enter Quiz |

Phoenix line format: **`"Think you can make a {cocktailName}?"`**

---

### Screen 2 — Quiz (Answering Questions)

| Element | Position (2048 coordinates) | Notes |
|---|---|---|
| Question text | center-x:1199.5, top:292 | Current question |
| Phoenix subtitle | left:834, top:414 | Sarcastic text (shown before answering; replaced with feedback after answering) |
| Answer box 1 | left:834, top:512, w:818, h:76 | hover dark↔white |
| Answer box 2 | left:834, top:638, w:818, h:76 | |
| Answer box 3 | left:834, top:764, w:818, h:76 | |
| Hearts × 5 | x:1603/1686/1768/1851/1934, y:67 | 58.7×44px, filled/empty |

**Answer feedback flow (per question):**
1. User clicks an option
2. Correct → option box highlights green, subtitle replaced with Phoenix's reluctant positive comment
3. Incorrect → selected box turns red, correct answer turns green, lose 1 heart, subtitle replaced with Phoenix's sharp comment
4. After 1500ms, automatically advance to the next question (or result page)

**Heart rules:**
- Always complete all 5 questions, no early exit
- Incorrect answer → lose 1 heart
- Remaining hearts at the end = score (0–5)

---

### Screen 3 — Result

| Element | Position (2048 coordinates) | Notes |
|---|---|---|
| Background image | Home component (Figma composite) | Includes score display area |
| Score number | Figma coordinates TBD | Overlaid on background image, format `X / 5` |
| Phoenix comment | Figma coordinates TBD | Displayed based on score tier (see table below) |
| `>Back<` | left:980, top:900 | Return to bar scene |
| `>Re-Start<` | left:1110, top:900 (approx.) | Restart with the same cocktail |

**Phoenix tiered comments:**

| Score | Comment |
|---|---|
| 5/5 | "...Fine. You actually did it. Don't let it go to your head." |
| 4/5 | "Close enough. I've seen worse. Not much worse, but worse." |
| 3/5 | "Mediocre. Just like everything else about you." |
| 2/5 | "That was painful to watch. Did you even try?" |
| 1/5 | "One out of five. I'd say try harder, but I'm not sure it would help." |
| 0/5 | "Out. Now. Come back when you know what a cocktail is." |

---

## III. Question Generation Algorithm

### Data Source

`docs/project/Cocktail-List.md` — 31 recipes, each containing:
- Name and preparation method (shake / stir / build)
- Ingredient list (with proportions)
- Numbered steps

### Three Question Types

Each game generates 5 questions from a single cocktail, randomly mixing the following types:

#### Type A — Base Spirit Identification
```
Question: What's the base spirit in a {cocktail}?
Correct option: the base spirit of that recipe
Wrong options: 2 randomly selected base spirits from other recipes (no duplicates)
```

#### Type B — Step Content
```
Question: Which step is part of making a {cocktail}?
Correct option: one randomly selected step from that recipe
Wrong options: 2 randomly selected steps from other recipes
```

#### Type C — Preparation Method
```
Question: How is a {cocktail} prepared?
Correct option: that recipe's method (shake / stir / build)
Wrong options: the other two methods
```

### Generation Rules

```python
def generate_questions(cocktail_name, cocktail_data, all_cocktails, count=5):
    """
    cocktail_data: { name, method, ingredients, steps }
    all_cocktails: all 31 recipes
    returns: [ { question, options:[str×3], correctIndex:0|1|2 }, ... ]
    """
    # 1. Generate candidate questions by type
    # 2. Randomly shuffle option order (correctIndex moves with it)
    # 3. Randomly select count questions, ensuring type distribution is balanced
```

Wrong option source: randomly selected from `all_cocktails` excluding the current cocktail, ensuring no duplicates and semantic coherence (same-category comparisons).

---

## IV. Interface Definitions

### Trigger (server.py → chat.js → game)

Already implemented:
```python
# server.py already implemented
{ "reply": "...", "game": "Whiskey Sour", "suggestions": [...] }
```

Already implemented:
```js
// chat.js already implemented
window.startMixingGame = function(cocktailName) { ... }
```

Implemented in `mixing-game.js` — `window.startMixingGame(cocktailName)` handles full game state.

### Component Props (additions relative to proto)

**Intro**
```ts
onStart: () => void          // arrow click
cocktailName: string         // replaces hardcoded text
```

**Quiz AnswerHover**
```ts
correctIndex: number         // 0|1|2, position of correct answer
onAnswer: (isCorrect: boolean, selectedIndex: number) => void
```

**Result**
```ts
score: number                // 0–5 (remaining hearts)
cocktailName: string         // result page title
onBack: () => void
onRestart: () => void
```

---

## V. Implementation Approach

Consistent with the bar scene HTML layer: **plain vanilla HTML/CSS/JS, 2048px coordinate system, no React**.

The three screens are child divs inside `#mixing-game-layer`, with only one visible at a time.

```html
<div id="mixing-game-layer" style="display:none;">       <!-- z-index: 15, above bar-layer -->
  <div id="mg-intro"  style="display:none;">...</div>
  <div id="mg-quiz"   style="display:none;">...</div>
  <div id="mg-result" style="display:none;">...</div>
</div>
```

`window.startMixingGame(cocktailName)` is responsible for:
1. Parsing cocktail data and generating 5 questions
2. Showing the Intro screen

Cocktail data is hardcoded on the frontend (manually structured from Cocktail-List.md, or returned alongside the `/chat` response from server.py).

---

## VI. Integration Points with Existing Code

| File | Changes |
|---|---|
| `index.html` | Add `#mixing-game-layer` and the HTML structure for the three sub-screens |
| `style.css` | Add mixing game styles (2048px coordinates) |
| `main.js` | `setBarLayerVisible` update: bar-layer remains visible when mixing game is shown (as background) |
| `chat.js` | Implement `window.startMixingGame`, replacing the current placeholder |
| `server.py` | Already implemented, no changes needed |
| New file `mixing-game.js` | Game logic: question generation, state machine, screen switching |
