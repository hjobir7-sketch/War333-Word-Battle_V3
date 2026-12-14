# HANDOFF — next developer / AI

1. Read `PROJECT_STATE.md`, `AGENTS.md`, `MASTER_TASK.md`, `BUG_REGISTER.md`.
2. Confirm working tree root has `server.js`, `index.html`, `package.json`, `words.json`, `words.csv`, `render.yaml`, `.node-version` and `assets/`.
3. Do not overwrite the original source archives under `backups/source_archives/`.
4. AI Do‘st is `POST /api/friend` using `GROQ_API_KEY`; Tutor and TTS still require `OPENAI_API_KEY`.
5. Check GitHub root and Render commit independently; this ZIP does not prove that a live deployment was updated.
6. Start with read-only deeper review of WebSocket auth, Telegram initData validation, economy trust boundary and AI quotas.
7. Do not deploy production or migrate/delete data without owner approval.
8. Update `PROJECT_STATE.md`, `TEST_RESULTS.md`, `BUG_REGISTER.md` and `CHANGELOG.md` before handoff.
