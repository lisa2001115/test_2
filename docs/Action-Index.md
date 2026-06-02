# Action Index

> Single entry point for all action items. Check here before each work session; update status when done.  
> Last updated: 2026-05-31

---

## Status Labels
`🔲 To do` · `🔄 In progress` · `⛔ Blocked` · `✅ Done`

## Dependency Labels (Notes column)
`← X` means "requires X to be done before starting" · `→ X,Y` means "unlocks X and Y when done"

---

## ⚡ Items That Can Be Parallelized Right Now

| Item | Owner |
|---|---|
| G3 — Bar scene interaction map | Lisa |
| G6 — Recipe presentation approach | Lisa |
| D1 — Confirm final asset versions | Lisa |
| T9 — Scene transition animations | Lisa |

---

## 🌍 World-Building

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| W1 | Define era / world setting | Lisa (lead) | ✅ Done | Near-future augmentation; see project/Worldbuilding.md |
| W2 | Bar name, identity, and "hidden" setting | Lisa | ✅ Done | Nameless bar, exists in the gap between anesthesia, no name needed |
| W3 | World-building's influence on Phoenix character → add to prompt | Lisa | ✅ Done | Written into Phoenix-Prompt.md |

---

## 🎮 Game Design

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| G1 | Define user journey direction | Lisa | ✅ Done | Using v2; see design/Flow-v2.md |
| G2 | Scene design: entry screen (Story-Intro + GS + Bar-Intro) | Lisa | ✅ Done | All 23 frames implemented, → T16 ✅ |
| G3 | Scene design: bar scene interaction map | Lisa | ✅ Done | → unlocks G5 |
| G4 | Dialog UI design: position & style | Lisa | ✅ Done | Figma design exists; see Figma-Sync.md → T18 |
| G5 | Exact behavior of bottle clicks | Lisa | ✅ Done | ← G3 |
| G6 | Recipe presentation approach | Lisa | ✅ Done | Recommend plain text first, upgrade to card later |
| G7 | Mixing Game question source | Lisa | ✅ Done | All 31 cocktail steps integrated into Cocktail-List.md |
| G8 | Mixing Game UI design (question layout / progress bar / result screen) | Lisa | ✅ Done | Figma design exists; see Figma-Sync.md → T19 |
| G9 | Phoenix → Mixing Game communication protocol | Lisa | ✅ Done | `[GAME:cocktail_name]` marker, server.py implemented |

---

## 🧑‍🎤 Character & AI

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| A1 | Phoenix system prompt design | Lisa | ✅ Done | See character/Phoenix-Prompt.md |
| A2 | Conversation state management | Lisa | ✅ Done | messages array in chat.js, full history sent with each request |
| A3 | Phoenix blink frame | Lisa | ✅ Done | No prerequisites |
| A4 | Phoenix talking frame | Lisa | ✅ Done | No prerequisites |

---

## 🛠 Technical

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| T1 | Confirm internal render resolution | Lisa | ✅ Done | 1024×576, confirmed in main.js |
| T2 | Project scaffold | Codex | ✅ Done | PR #23 merged, includes T3-T8/T15/A2 |
| T3 | Kaplay integration, two scenes switchable | Codex | ✅ Done | main.js |
| T4 | HTML overlay chat box base implementation | Codex | ✅ Done | index.html + chat.js |
| T5 | Flask /chat route integrated with AI API | Codex | ✅ Done | server.py |
| T6 | Bottle click → inject context end-to-end | Codex | ✅ Done | main.js onClick + chat.js injectBottleContext |
| T7 | Typewriter effect | Codex | ✅ Done | chat.js typewriter() |
| T8 | Light flicker animation | Codex | ✅ Done | main.js dimmer opacity onUpdate |
| T9 | Scene transition animations | Lisa | ✅ Done | Currently instant-cut; needs fade in/out |
| T10 | Update CLAUDE.md (new tech stack) | Lisa | ✅ Done | — |
| T11 | Confirm deployment approach | Lisa | ✅ Done | Docker → own cloud server + domain, nginx + gunicorn |
| T12 | Phoenix knowledge base injection method | Lisa | ✅ Done | Full injection, server.py reads Cocktail-List.md on startup |
| T13 | Dockerfile + docker-compose.yml | Lisa | ✅ Done  | nginx + gunicorn + Flask |
| T14 | Gunicorn production server | Lisa | ✅ Done  | Add to Dockerfile CMD, requirements.txt already includes it |
| T15 | Phoenix AI Harness | Codex | ✅ Done | server.py PhoenixAI class |
| T16 | Intro narrative sequence implementation (P1) | Lisa | ✅ Done | Story-Intro 11 frames + GS 8 frames + Bar-Intro 4 frames, composite export approach |
| T17 | Phoenix 6-frame animation integration (P2) | Lisa | ✅ Done | img.src swap, phoenixSpritePaths, blink timer; idle_talk/shake_blink defined but not triggered |
| T18 | Chat UI style alignment (P3) | Lisa | ✅ Done | Bar scene migrated to HTML layer (2048px coordinates), speech bubble + chat panel match proto2 |
| T19 | Mixing Game full UI (P4) | Lisa | ✅ Done | See docs/design/MixingGame-Design.md; 3 screens (Intro/Quiz/Result) + auto question generation + heart system; fully implemented in mixing-game.js |

---

## 🖼 Design Assets

| # | Item | Owner | Status | Notes |
|---|---|---|---|---|
| D1 | Confirm all existing assets are final versions | Lisa | ✅ Done | → unlocks T1 (placeholder at 1024×576, fine-tune after final confirmation) |
| D2 | Phoenix blink frame delivery | Lisa | ✅ Done | = A3, 600×900, transparent background |
| D3 | Phoenix talking frame delivery | Lisa | ✅ Done | = A4, 600×900, transparent background |
| D4 | Pixel font selection | Lisa | ✅ Done | docs/Lisa/Press_Start_2P |

---

## ✅ Completed

| Item | Completion Date |
|---|---|
| Confirmed project pivot direction (pixel art AI bar) | 2026-05-21 |
| Confirmed tech stack (Kaplay + Flask) | 2026-05-27 |
| Set up v2 branch, cleaned up v1 code | 2026-05-27 |
| Initial design assets delivered (splash/home/Phoenix/7 bottles) | 2026-05-27 |
| Phoenix personality questionnaire returned | 2026-05-27 |
| Set up docs index | 2026-05-27 |
| Confirmed user journey direction: v2 high-freedom | 2026-05-27 |
| Updated CLAUDE.md | 2026-05-27 |
| Phoenix system prompt full version | 2026-05-27 |
| Asset Spec sent to Lisa | 2026-05-27 |
| Pixel font confirmed: ARCADECLASSIC | 2026-05-27 |
| W1/W2/W3 all world-building complete | 2026-05-27 |
| A1 Phoenix system prompt | 2026-05-27 |
| G7 all 31 cocktail steps integrated | 2026-05-28 |
| G9 communication protocol confirmed ([GAME:] marker) | 2026-05-28 |
| T11 deployment approach confirmed | 2026-05-28 |
| T12 knowledge base injection method confirmed | 2026-05-28 |
| T2 project scaffold complete (PR #23 merged) | 2026-05-28 |
| T16 all Intro sequences implemented (Story-Intro + GS + Bar-Intro, 23 frames) | 2026-05-31 |
| G2 entry screen scene design complete | 2026-05-31 |
