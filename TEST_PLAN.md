# Test Plan

## A. Бажарилган локал static checks

Натижалар `TEST_RESULTS.md` да. ZIP integrity, Node syntax, inline JS syntax, JSON/CSV parse ва CSS parse текширувлари ўтган.

## B. V8.9 acceptance tests

### Backend / HTTP
- `/health` 200 ва expected JSON.
- `/api/rooms` open/started/full room фильтрлари.
- Unknown route 404; methods validation.
- Empty/malformed JSON, oversized body -> consistent 4xx response.
- AI route: missing key, valid/invalid key, provider 429/5xx, timeout, invalid/empty output.

### AI Do‘st / Tutor / TTS
- Groq'га valid prompt/history; Uzbek/English/Russian response; context history.
- `GROQ_API_KEY` йўқ ҳолатда аниқ 503.
- `GROQ_MODEL` override.
- AI Tutor ва TTS учун алоҳида OpenAI key behavior.
- Request quotas, prompt-size limit, timeout, retries and privacy checks.

### WebSocket / Multiplayer
- 2, 3, 8 player room; 9th player denied.
- Host-only start; duplicate join/name collision; room isolation.
- All six translation directions.
- Correct/wrong answer, repeated answer, stale step, deadline.
- 1–2 player disconnect, reconnect policy, room closure.
- malformed JSON, oversized payload, 31+ messages/sec.
- Unauthenticated/expired identity rejected after auth implementation.

### Frontend / persistence
- All buttons/menu actions; no console errors.
- 320, 360, 390, 430, 768, 1024, 1440, 1920 px.
- localStorage refresh/restart/corruption/export/import.
- Telegram safe area, Back Button, virtual keyboard and initData auth.
- Loading, empty, offline, error and success states.

### Data / education
- Translation correctness, duplicates, IPA/audio, example naturalness, level assignment, content provenance/licence.
- CEFR A1–C2 course coverage; spacing algorithm and mastery tracking.
- Accept multiple valid translations where appropriate.

### Security / operations
- OWASP checks: XSS, CSRF, injection, IDOR, broken access control, CORS, headers, session expiry, replay, WebSocket auth.
- Dependency audit and lockfile.
- Backup/restore rehearsal in staging.
- 10/50/100/500/1000 concurrent-user load tests only in authorized staging.

## C. Release gates

- V8.9: no open P0/P1 stability defects; battle/API tests pass.
- V9.0: auth/RBAC, migration/backup, economy integrity and threat model accepted.
- V9.1–V10.0: education content, battle modes, AI safety, design and accessibility criteria pass.
- Performance targets (LCP ≤2.5s, INP ≤200ms, CLS ≤0.1) must include device/network/test environment evidence.
