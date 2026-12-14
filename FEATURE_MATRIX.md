# FEATURE MATRIX

Бу матрица `FEATURE_INVENTORY.md` нинг қисқа кўриниши.

| Domain | Current baseline | Target version | Acceptance evidence |
|---|---|---|---|
| Core frontend | Monolithic `index.html` | V8.9 / V10 | Browser E2E and responsive matrix |
| AI Do‘st | Groq `/api/friend` | V8.8.4 retained; V9.3 enhanced | Real provider smoke, quota, timeout, privacy |
| AI Tutor/TTS | OpenAI endpoints | V9.3 provider gateway | Real API and fallback tests |
| Multiplayer | In-memory WebSocket rooms | V8.9/V9.2 | 2–8 player, reconnect, auth, fairness |
| Dictionary | 132 entries JSON/CSV | V9.1 | Editorial QA and CEFR coverage |
| Identity | Telegram frontend bridge | V9.0 | Server-side verification/RBAC |
| Persistence | localStorage | V9.0 | PostgreSQL migration + restore tests |
| Admin/Parent/Teacher | Not verified in source | V9.0/V10 | Permission tests and user acceptance |
| PWA | Not verified | V10 | Install/offline/browser matrix |
