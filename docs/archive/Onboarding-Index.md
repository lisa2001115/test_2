
❯ Question 1: Lisa should know — she read the Flow2 docs at the time. Question 2: Probably not clear — we haven't talked through that part yet. Question 3: She doesn't know, and honestly I haven't fully worked through the mechanics myself either.
  Question 4: Maybe knows, maybe not — call it 50/50. Question 5: Knows.
  Also, the "challenge" I mentioned wasn't an invitation for you to challenge me right now — I was just quoting the question you raised earlier about "how much has been synced to Lisa." Finally, I don't need you to dive straight into each section's details — give me an Index first so I can work through the docs and get my own understanding and sense of control up to speed. With all that said, let's talk.
  
⏺ Got it — you're referring to yesterday's PM assessment conclusions, not asking me to re-challenge you now.

  Here's the Index directly. The goal: work through this in order, and in 1–2 hours you'll have enough command of your own project to have a confident conversation with Lisa.

  ---
  Self-Onboarding Index
  
  Layer 1: The Full Picture (10 minutes)

  Read: docs/design/Flow-v2.md

  Be able to answer:
  - What does the user experience from the moment they open the page to receiving a drink recommendation?
  - When does Phoenix trigger the Mixing Game? Does the user choose it, or does Phoenix decide?
  - What role does bottle-clicking play in the overall flow?

  ---
  Layer 2: The Technical Reality (20 minutes)
  
  Read: index.html + main.js + chat.js (no need to go line by line — just get the structure)

  Be able to answer:
  - What is the relationship between the canvas and the chat box? Why isn't the chat box drawn on the canvas?
  - When a user clicks a bottle, what steps happen before Phoenix responds?
  - How does Phoenix "know" to trigger the Mixing Game? (The [GAME:] mechanism from G9)

  Note: This is the layer you said you haven't fully understood yet — spend the most time here. Once you understand the canvas + HTML overlay relationship, you'll be able to explain to Lisa why G4 (chat box design) and G3 (scene interactions) are two separate concerns.

  ---
  Layer 3: How Lisa's Work Connects (15 minutes)
  
  No reading needed — answer this in your head:

  ┌─────────────────────┬──────────────────┬─────────────────────────────┬───────────────────────────────────────┐
  │     Lisa's Task     │ What She Delivers│   What It Becomes in-Game   │         Lisa Handles Implementation   │
  ├─────────────────────┼──────────────────┼─────────────────────────────┼───────────────────────────────────────┤
  │ G3 Bar Scene Map    │ ?                │ What elements respond to clicks │ Adjust coordinates and onClick in main.js │
  ├─────────────────────┼──────────────────┼─────────────────────────────┼───────────────────────────────────────┤
  │ G4 Chat UI          │ ?                │ Visual appearance of chat box │ Update style.css per design           │
  ├─────────────────────┼──────────────────┼─────────────────────────────┼───────────────────────────────────────┤
  │ A3/A4 Animation Frames │ Two PNGs     │ Image swap when Phoenix speaks/blinks │ setPhoenixState in main.js is already wired up │
  ├─────────────────────┼──────────────────┼─────────────────────────────┼───────────────────────────────────────┤
  │ G8 Mixing Game UI   │ ?                │ Visual design of the quiz screen │ Implement full Mixing Game logic    │
  └─────────────────────┴──────────────────┴─────────────────────────────┴───────────────────────────────────────┘

  Purpose of this layer: Get clear on what the deliverable format is for each of Lisa's tasks. Right now G3/G4/G8 "What She Delivers" are all blank — figuring that out is the most important thing to do before your sync with Lisa.

  ---
  Layer 4: Remaining Work and Sequencing (10 minutes)

  Read: docs/Action-Index.md — only the unfinished items

  Be able to answer:
  - Which tasks can only move forward with Lisa?
  - Which tasks can start right now with no dependencies?
  - What can realistically be completed on Friday / Saturday / Sunday / Monday?

  ---
  Layer 5: Open Decisions (5 minutes)
  
  Read: docs/design/Design-Decisions.md

  Be able to answer: G7 is done — among the remaining open decisions, which ones can be locked down right after your Lisa sync?

  ---
  Three Things to Clarify Before Talking to Lisa
  
  1. G3 deliverable format: Lisa needs to give you a "map" — which areas are clickable and what visual feedback each gets. Whether that's an annotated screenshot or a written description is up to you to decide.
  2. G4 deliverable format: Lisa needs to design the chat box. She needs to know the chat box is an HTML element (not drawn on canvas) and its styles can be fully controlled with CSS. What format she delivers the design in is something you two decide together.
  3. Latest delivery deadline: Submitting Monday afternoon — work backwards. The Mixing Game is the most complex piece; what's the minimum time Lisa needs to implement it? Count back from that to set the G8 design deadline.

  ---
  Work through this Index in order and you should have enough command of the project to open that Lisa sync. Where do you want to start?
