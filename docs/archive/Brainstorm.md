# Brainstorm — User Journey Directions

> Status: source material archived, v2 selected · Last updated: 2026-05-27

---

## Background

The core of the game is the player's conversation with AI bartender Phoenix, with interactive elements (bottles, etc.) as support.
Both directions below have potential and are kept here for future design reference.

---

## Direction A — "Atmosphere First / Open-Ended"

### Concept
No fixed flow. Phoenix opens however she likes; the player can talk about anything — how their day went, what they want to drink, or just rambling. Based on where the whole conversation goes, at some natural moment Phoenix says "I know what I'm making for you" and recommends a recipe. The player can leave whenever, or keep talking.

### Feels like
Sitting up late at night with someone who knows you well (but doesn't necessarily have your best interests at heart).

### Strengths
- Most freeform, strongest atmosphere
- Maximum room for the AI to improvise — conversation can go anywhere
- True to Phoenix's actual personality (naturally unpredictable, doesn't follow a script)

### Drawbacks
- Players may not know "what they're supposed to do" — Phoenix needs the ability to guide without seeming forced
- Highest demands on system prompt quality

### 9-day feasibility
✅ Moderate — main challenge is Phoenix prompt quality

---

## Direction B — "Ritual / Structured Journey"

### Concept
Each time the player enters the bar, they experience a structured arc:

```
Phoenix opens (cold / expressionless)
  → asks how you're feeling tonight (one open question)
  → player responds
  → Phoenix asks a second question (flavor / direction)
  → player responds, or clicks a bottle as a hint
  → Phoenix "thinks" (loading animation)
  → Phoenix announces: this drink is made for you
  → recipe appears (like a card)
  → can keep talking about how to mix it, or leave
```

### Feels like
A highly skilled but deeply indifferent bartender making a drink specifically for you — you're not sure if she likes you, but the result is right.

### Strengths
- Has a complete arc; player experiences a sense of completion
- All practical needs satisfied naturally
- Fixed structure, easier to control in development

### Drawbacks
- Slightly less freeform than A
- Conversation state needs managing (which question to ask at which stage)

### 9-day feasibility
✅✅ Easiest to control, well-suited for deadline delivery

---

## Current Lean

**A + B hybrid**: B's structure as the backbone (guarantees a complete experience), A's freedom as the complement (Phoenix doesn't feel rigid).
Exact hybrid approach to be determined in the game design meeting.

---

## Related Files
- [[Pivot]] — overall project direction and tech stack
- [[Phoenix-Character-Sheet]] — Phoenix personality source material
- [[Phx-Answer]] — Phoenix's completed questionnaire
