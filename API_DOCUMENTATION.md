# API DOCUMENTATION — V8.8.4 source map

| Method | Path | Provider / purpose | Required config |
|---|---|---|---|
| GET | `/health` | Server status and room count | none |
| GET | `/api/rooms` | List open multiplayer rooms | none |
| POST | `/api/friend` | AI Do‘st chat completion via Groq | `GROQ_API_KEY`; optional `GROQ_MODEL` |
| POST | `/api/tutor` | AI Tutor chat completion via OpenAI | `OPENAI_API_KEY`; optional `OPENAI_MODEL` |
| POST | `/api/tts` | Text-to-speech via OpenAI | `OPENAI_API_KEY`; optional `OPENAI_TTS_MODEL` |

## Request shape observed

`/api/friend` and `/api/tutor`: JSON `{ "question": "...", "history": [{"role":"user|assistant","content":"..."}] }`. `question` must be non-empty; server truncates prompt/history.

`/api/tts`: JSON `{ "text": "...", "voice": "coral" }`; voice is allow-listed in source.

## WebSocket events observed

Client/server event names include `ping`, `pong`, `join`, `lobby`, `start`, `leave`, `use_totem`, `use_life`, `use_strength`, `answer`, `battle_state`, `question`, `feedback`, `accepted`, `totem_used`, `life_used`, `strength_used`, `end`, `error`. Exact client payload contracts must be cross-checked in frontend before implementation.

Authentication, method/error behavior, rate limits and runtime semantics require test verification. This document is a source-derived map, not a formal OpenAPI contract.
