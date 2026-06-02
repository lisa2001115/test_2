# Design Decisions

> Last updated: 2026-05-29

---

## ✅ Finalized

| Decision | Conclusion |
|---|---|
| **G7 Mixing Game question source** | Step-based questions. All 31 recipe steps have been integrated into Cocktail-List.md |
| **G9 Phoenix game trigger protocol** | Structured marker `[GAME:cocktail_name]`, parsed by server.py, stripped on the frontend before triggering |
| **T11 Deployment plan** | Docker build → personal cloud server + personal domain, nginx + gunicorn |
| **T12 Phoenix knowledge injection** | Full injection — server.py reads Cocktail-List.md at startup and prepends it to the system message |

---

## 🔲 Pending

| Decision | Options / Notes |
|---|---|
| **G6 Recipe presentation method** | Plain text in conversation / pop-up card / other — Lisa to decide |
