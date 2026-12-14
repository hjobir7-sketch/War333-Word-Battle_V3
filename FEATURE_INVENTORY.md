# Feature Inventory

Статуслар: `VERIFIED WORKING`, `PARTIALLY WORKING`, `BROKEN`, `NOT IMPLEMENTED`, `NOT TESTED`, `BLOCKED`. Статик файлда мавжудлик runtime'да ишлашини исботламайди.

| Feature | Source evidence | Status | Изоҳ / кейинги синов |
|---|---|---|---|
| Асосий browser game UI | `index.html` | PARTIALLY WORKING | Syntax текширилди; UI interaction browser test йўқ |
| AI Do‘st | `server.js:72-119`; frontend `index.html` `/api/friend` | NOT TESTED | Groq key/model билан live request керак |
| AI Tutor | `server.js:121-181`; frontend `/api/tutor` | NOT TESTED | OpenAI key талаб қилинади |
| AI TTS | `server.js:24-70`; frontend `/api/tts` | NOT TESTED | OpenAI key/audio response керак |
| HTTP health | `/health` | PARTIALLY WORKING | Route source'да бор; HTTP request юборилмаган |
| Room listing | `/api/rooms` | PARTIALLY WORKING | Route source'да бор; runtime test йўқ |
| WebSocket multiplayer | `server.js:193-451`; frontend WebSocket | NOT TESTED | 2–8 player/disconnect/auth tests очиқ |
| Translation directions | `DIRECTIONS` server constant | PARTIALLY WORKING | 6 йўналиш кодда бор; барча луғат жуфтлиги тўлиқлиги текширилмаган |
| Question pool | `words.json` (132 rows) | PARTIALLY WORKING | 20 савол танлаш коди бор; педагогик QA йўқ |
| localStorage save/load | `index.html` | PARTIALLY WORKING | Browser restart/restore test керак |
| Telegram UI bridge | `window.Telegram?.WebApp` | PARTIALLY WORKING | `initDataUnsafe` UI'да ишлатилади; серверда signature validation кўринмади |
| Telegram authentication | server source | NOT IMPLEMENTED / NOT VERIFIED | Backend initData validator аниқланмади |
| PostgreSQL persistence | Source inventory | NOT IMPLEMENTED | Schema/migration йўқ |
| Redis | Source inventory | NOT IMPLEMENTED | Бу босқичда талаб эмас |
| Admin panel | Source inventory | NOT IMPLEMENTED / NOT VERIFIED | Тасдиқланган admin route/UI аниқланмади |
| Parent/Teacher panel | Source inventory | NOT IMPLEMENTED / NOT VERIFIED | Тасдиқланган panel аниқланмади |
| PWA install/offline worker | Source inventory | NOT IMPLEMENTED / NOT VERIFIED | Manifest/service worker инвентарида йўқ |
| Automated test suite | `package.json` | NOT IMPLEMENTED | test script кўринмади |
| Dependency lockfile | Root source | NOT IMPLEMENTED | `package-lock.json` берилган архивда йўқ |
| CEFR A1–C2 curriculum | words data | PARTIALLY WORKING | dataset 132 entries; CEFR completeness/quality тасдиқланмаган |
| XP/token central authority | server/client review | NOT TESTED | Server-side authoritative ledger исботланмаган |

`NOT IMPLEMENTED / NOT VERIFIED` дегани мавжуд архивда далил топилмади; бошқа deployment/repository'да бор-йўқлиги алоҳида текширилиши керак.
