# WAR WORD BATTLE — V10.0 Global Premium / Phase 0

## Бу пакет нима?

Бу пакет — V10.0 йўлидаги биринчи босқич: **PHASE 0 — FULL PROJECT AUDIT**. Илованинг ишчи source baseline қисми V8.8.4 Groq AI Do‘st архивидан олинган. Асл V8.8.2, V8.8.3 ва V8.8.4 архивлари `backups/source_archives/` ичида ўзгартирилмаган ҳолда сақланган.

**Муҳим:** бу V10.0 тайёр маҳсулоти эмас. Янги PostgreSQL, Admin/Parent/Teacher panel, CEFR курслари, PWA, янги battle режимлари ва бошқа roadmap функциялари бу босқичда ишлаб чиқилмаган. Улар `MASTER_ROADMAP.md` да режа сифатида белгиланган.

## AI Do‘st

AI Do‘st сақланган ва V8.8.4 да Groq API орқали ишлайди: `POST /api/friend`. Hosting/локал муҳитда `GROQ_API_KEY` керак. `GROQ_MODEL` ихтиёрий; берилмаса source'даги default model ишлатилади.

**Эслатма:** `POST /api/tutor` ва `POST /api/tts` ҳали ҳам `OPENAI_API_KEY` талаб қилади. Groq калити бу икки endpoint ўрнини автоматик босмайди.

## Ишга тушириш

Талаб: Node.js 22.16.0 (`.node-version` да кўрсатилган), npm ва dependency install.

```bash
npm install
cp .env.example .env
# .env файлига GROQ_API_KEY ни киритинг
npm start
```

Windows PowerShell учун `.env.example` ни `.env` номи билан нусхалаб, қийматларни қўлда киритинг. `npm start` серверни ишга туширади. Бу муҳитда `ws` dependency ўрнатилмагани сабаб runtime smoke test бажарилмаган; тўлиқ test plan `TEST_PLAN.md` да.

## Render Environment Variables

- `GROQ_API_KEY` — AI Do‘st учун зарур.
- `GROQ_MODEL` — ихтиёрий model override.
- `OPENAI_API_KEY` — AI Tutor ва TTS учун, улардан фойдаланилса.
- `OPENAI_MODEL`, `OPENAI_TTS_MODEL` — ихтиёрий OpenAI model override.

API key'ларни GitHub'га ёки source code'га қўшманг. Илгари чат ёки screenshot'да кўрсатилган калитларни бекор қилиб, янгисини яратинг.

## Audit status

`node --check server.js`, inline JavaScript syntax, `package.json` / `words.json` JSON parse ва CSS parse текширувлари муваффақиятли. `words.json` ва `words.csv` 132 та луғат ёзувини беради. `ws` dependency локал муҳитда ўрнатилмагани учун server runtime, браузер, Telegram WebView, live AI provider, WebSocket multi-client ва security penetration test бажарилмаган.

Қолган ҳужжатлар: `AUDIT_REPORT.md`, `FEATURE_INVENTORY.md`, `BUG_REGISTER.md`, `SECURITY_REPORT.md`, `ARCHITECTURE_CURRENT.md`, `ARCHITECTURE_TARGET.md`, `TEST_PLAN.md`, `MASTER_ROADMAP.md`, `PROJECT_STATE.md`, `HANDOFF.md`.
