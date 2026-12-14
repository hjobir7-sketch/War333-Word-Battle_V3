# Architecture — Current (source-observed)

## Components

- **Frontend:** `index.html` — ягона ~1.81 MB файл; HTML, CSS ва browser JavaScript.
- **Backend:** Node.js built-in `http` server — `server.js`.
- **Realtime:** `ws` WebSocket server; room state `Map` memory'да сақланади.
- **Dictionary:** `words.json` ва `words.csv`; 132 row.
- **Assets:** `assets/warword_knight_castle.jpg`. HTML'да бу file path тўғридан-тўғри топилмаган; расмнинг амалдаги ишлатилиши browser QA талаб қилади.
- **Deployment:** `render.yaml`; Node version `.node-version` да 22.16.0.
- **Persistence:** frontend `localStorage` дан фойдаланади; source архивда database layer аниқланмади.

## HTTP endpoints

`GET /health`, `GET /api/rooms`, `POST /api/tts` (OpenAI), `POST /api/friend` (Groq), `POST /api/tutor` (OpenAI). Батафсил `API_DOCUMENTATION.md` да.

## Data flow

Browser UI -> HTTP endpoint -> provider API (AI routes). Multiplayer учун Browser -> WebSocket -> in-memory room state. Browser preferences/progressнинг бир қисми `localStorage`'да.

## Limitations

Бу source topology. Live Render deployment, account/session model, persistence, proxy settings, Telegram configuration ва network controls текширилмаган.
