# Game Design Flow — v2 High-Freedom Version

> ✅ **Confirmed — Current Execution Version** · 2026-05-27

---

## Core Principles

- No explicit "feature entry points" — everything emerges naturally from conversation
- Phoenix drives everything — decides when to recommend, when to challenge, when to give the cold shoulder
- The Mixing Game is not something the user "chooses to enter" — Phoenix suddenly throws it at you
- Bottles and scene elements are conversation triggers, not feature buttons
- No forced endpoint — like actually being at a bar

---

## Key Differences from v1

| | v1 Merged Approach | v2 High-Freedom |
|---|---|---|
| **Structure** | User follows a path | Conversation emerges naturally |
| **Mixing Game trigger** | User actively says "I want to try" | Phoenix initiates suddenly |
| **Recommendation timing** | Phoenix follows up 1-2 times and a recommendation always appears | Phoenix judges on their own |
| **Endpoint** | Receive poster / return to Bar after game ends | No endpoint |
| **Phoenix's vibe** | Cold but cooperative | Completely unpredictable |

---

## Full Flow Diagram

```
Entrance → START → Bar Scene
                       │
           Phoenix: "What do you want."
                       │
                  user starts chatting
                       │
            ┌──────────┼──────────────┐
            ▼          ▼              ▼
        user types   clicks bottle   stays silent
            │          │              │
            │    Phoenix picks it up  │
            │    talks about that     Phoenix ignores it
            │    bottle               for a while, then
            │          │              drops a cutting remark
            └────┬─────┘
                 │
                 ▼
         Phoenix responds freely
      (recommend / follow up / change topic / ignore)
                 │
         ┌───────┴──────────────────────┐
         ▼                              ▼
   Phoenix decides                Phoenix decides
   you've talked enough,           you need to prove yourself
   gives a recommendation
         │                              │
         ▼                              ▼
  AI cocktail card appears      Mixing Game starts suddenly
  Phoenix adds a short comment   "Let's see if you
                                 can actually do this."
         │                              │
         │                    ┌─────────┴──────────┐
         │                    ▼                    ▼
         │                 ≥ 4/5                < 4/5
         │                    │                    │
         │           Phoenix silent nod       Phoenix says
         │           no praise, but           the most cutting
         │           you feel it               thing possible
         │                    │                    │
         └────────────────────┴────────────────────┘
                              │
                         back to Bar
                    can keep chatting, can leave
                    no forced endpoint
```

---

## Key Behavior Design

### When does Phoenix give a recommendation?
Not triggered by the user — Phoenix judges on their own. Could be:
- After 3-4 rounds of conversation
- User says a trigger phrase ("I don't know", "surprise me", "whatever")
- Phoenix just says: "I know what you need."

### When does Phoenix trigger the Mixing Game?
Phoenix decides. Could be:
- User says "sounds good" / "interesting" after receiving a recommendation
- Phoenix provokes directly: "You think you can make this? Let's find out."
- User lets slip during conversation that they know how to mix drinks → Phoenix issues a challenge

### What happens when the user goes silent?
Phoenix doesn't push, but after silence exceeds a certain time:
- "You going to order something or just stand there."
- "I don't have all night."

### Mixing Game result handling
- **≥ 4/5**: Phoenix silent nod, no praise, but the user feels it
- **< 4/5**: Phoenix says the most cutting thing, e.g.:
  - "This is painful to watch."
  - "Did you even try?"
  - "Come back when you've learned something."

---

## 9-Day Feasibility

Extra challenge vs. v1: Phoenix's AI judgment logic needs to be good enough that "autonomous decision-making" feels natural rather than random. At its core this is system prompt quality + simple state management of conversation turns — not technically complex.

---

## Related Files
- [[Design-Flow-v1]] — Structured merged approach (reference version)
- [[Brainstorm-Journey]] — Direction A / B original brainstorm
- [[Phx-Answer]] — Phoenix personality ingredients
