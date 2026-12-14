# Security Report — Initial Static Review

**Ҳолат: NOT CERTIFIED.** Бу penetration test ёки production security approval эмас.

## Кузатилган ҳимоя чоралари

- API key'лар environment variable орқали ўқилади: Groq `GROQ_API_KEY`; OpenAI `OPENAI_API_KEY`.
- AI route'ларда body buffer лимитлари бор: TTS 18,000 bytes; Friend 24,000 bytes; Tutor 20,000 bytes.
- Савол/матн ва history миқдори кесилади.
- WebSocket `maxPayload: 4096` билан очилган.
- WebSocket message per-connection 1 секунд ойнасида 30 та limit'га эга.
- HTML response'да `X-Content-Type-Options: nosniff` ва `Referrer-Policy` бор.

## Очиқ текширувлар / хавфлар

1. Telegram `initData` signature ва `auth_date` серверда текширилиши аниқланмади. UI `initDataUnsafe` ни ўқийди, бу сервер authentication ўрнини босмайди.
2. WebSocket handshake authentication ва room authorization исботланмаган.
3. AI HTTP endpoint'лари учун per-user/IP throttling ва умумий харажат лимити топилмади.
4. Provider fetch timeout/retry/circuit breaker аниқланмади.
5. HTTP response'ларда CSP, HSTS, frame policy ва CORS policy аниқ кўринмади; deployment proxy/security settings ҳам текширилмаган.
6. localStorage'даги state сервердаги identity/ledger билан тасдиқланиши аниқланмади.
7. `ws` ва бошқа dependency'лар учун lockfile/аудит натижаси йўқ.
8. User supplied text, display names, HTML output encoding ва DOM sinks XSS нуқтаи назаридан browser test талаб қилади.

## P0–P3

- **P0:** ушбу статик кўрикда аниқ P0 incident ёки исботланган critical exploit топилмади. Бу хавф йўқ дегани эмас.
- **P1:** Telegram/WebSocket identity, AI abuse/financial cost control, client-side state/economy integrity.
- **P2:** headers, dependency reproducibility, body limit UX, data QA.
- **P3:** documentation/version consistency.

## Secret handling

Ҳеч қандай ҳақиқий API key бу ZIP'га киритилмаган. Аввал чат, screenshot, log ёки source control'га кириб қолган калитларни provider dashboard'да revoke қилиб, янгисини яратиш керак. `.env.example` фақат бўш placeholder'лардан иборат.
