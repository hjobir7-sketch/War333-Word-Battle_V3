# Architecture — Target Proposal (phased)

## Қоидалар

- Мавжуд Node.js/WebSocket ўйини regression test'лар билан сақланади.
- PostgreSQL фақат data model, migration, backup ва restore режаси тасдиқлангач киритилади.
- Redis фақат ўлчанган concurrency/cache талаблари асосланса қўшилади.
- TypeScript босқичма-босқич қўлланади; тўлиқ rewrite йўқ.
- HTTP API ва WebSocket учун ягона authentication/session контексти бўлади.
- XP, tokens, inventory, rankings ва rewards сервер томонидан ҳисобланади; идемпотент ledger қўлланади.
- AI provider abstraction: model config, quotas, timeout, retries, circuit breaker, usage ledger, age/privacy rules.
- Frontend modularization кичик extraction commit'лар ва regression билан амалга ошади.

## Target layers

1. Edge/security: HTTPS, headers, rate limit, request size validation.
2. Identity: Telegram initData verification, web auth, session/RBAC.
3. Application: learning, dictionary, battle, economy, notification, admin use cases.
4. Data: PostgreSQL + migrations + backup; Redis optional.
5. Realtime: authenticated WebSocket, room ownership, reconnect and event validation.
6. AI gateway: Groq/OpenAI adapter, usage limits, safety and structured validation.
7. Observability: structured logs, health/readiness, metrics, audit logs.

Ҳеч бир target component бу baseline'да аллақачон бор деб ҳисобланмайди.
