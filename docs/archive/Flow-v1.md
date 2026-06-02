# Game Design Flow — v1 Merged Approach

> Merged from: Direction A (open-ended) + Direction B (ceremonial) + Lisa Flow (Mixing Game + AI poster)  
> ~~Pending evaluation~~ · **Archived, not adopted, for reference** · 2026-05-27

---

## Core Principles

- Bar scene = hub (not a Dashboard)
- Phoenix = protagonist throughout (not a side character)
- Keep Lisa's two best mechanics: Mixing Game + AI poster
- Remove Browse Menu

---

## Full Flow Diagram

```
┌─────────────────────────────────┐
│         Entrance Screen          │
│   [dark gothic style, Phoenix's bar]  │
│         [START]  [QUIT]          │
└──────────────┬──────────────────┘
               │ START
               ▼
┌─────────────────────────────────────────────────────┐
│                   Bar Scene (main scene)              │
│                                                      │
│  Phoenix: "What do you want." (cold, expressionless)  │
│                                                      │
│  [chat box] ←── user types freely                    │
│  [bottle area] ←── click = quick inject taste pref   │
│                                                      │
└──────────────┬───────────────────────────────────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
  user describes      user clicks
  mood/taste          a bottle
       │                │
       └───────┬────────┘
               ▼
    Phoenix follows up with 1-2 questions
    (flavor direction / alcohol preference)
               │
               ▼
    Phoenix "thinking" (loading)
               │
               ▼
    ┌──────────────────────┐
    │   AI-generated cocktail poster  │
    │  (recipe + visual presentation) │
    └──────────┬───────────┘
               │
       ┌───────┴──────────┐
       ▼                  ▼
  user is satisfied     user says
  return to Bar chat    "I want to try it myself"
                               │
                               ▼
                    ┌────────────────────┐
                    │    Mixing Game      │
                    │  5 rounds of MCQs   │
                    │  (bartending step   │
                    │   judgment)         │
                    └──────────┬─────────┘
                               │
                    ┌──────────┴──────────┐
                    ▼                     ▼
                 ≥ 4/5                 < 4/5
                    │                     │
            celebration screen 🎉   Phoenix drops a cutting line 😈
                    │                     │
                    └──────────┬──────────┘
                               ▼
                          back to Bar Scene
```

---

## Node Design Details

### Entrance Screen
- Consistent with Lisa's Entrance.png
- START → fade transition into bar scene
- QUIT → decorative button (or close page)

### Bar Scene — Main Scene
- Phoenix opens with one cold line, then waits
- Chat box on the right or bottom, pixel art style
- 6 clickable bottles, each injecting different context:
  - Click Gin → Phoenix: "Gin. Interesting." then follows up
  - Click Whisky → Phoenix: "Classic. What kind of person are you?"
- Phoenix speaks English throughout, cold tone, occasionally cutting

### AI Poster Generation
- After Phoenix recommends, a cocktail card appears on screen
- Card content: recipe name + ingredients + steps + Phoenix-style short comment
- Visual: old-school bar menu card, pixel art style
- Claude API generates the text content, Lisa designs the card style

### Mixing Game
- Triggered naturally from conversation (user actively says "I want to try")
- 5 rounds of multiple-choice questions, each round is a bartending step judgment question
- Failure lines in Phoenix's real voice:
  - "This is painful to watch."
  - "Did you even try?"
- On success Phoenix just nods, doesn't praise you

---

## Mapping to the Three Source Directions

| Source | What was kept |
|---|---|
| **Direction A** | Phoenix in open conversation throughout, no forced flow, can just chat |
| **Direction B** | Complete arc: chat → follow-up questions → recommendation → poster |
| **Lisa's Design** | Mixing Game + AI poster + Phoenix's cutting lines |

Browse Menu removed entirely. Recipe data becomes the question source for Mixing Game and Phoenix's knowledge base.
