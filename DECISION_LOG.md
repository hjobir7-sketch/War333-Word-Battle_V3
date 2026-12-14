# DECISION LOG

| Decision | Date | Rationale | Consequence |
|---|---|---|---|
| Use V8.8.4 Groq AI Do‘st as root code baseline | 2026-12-13 | Newest supplied integration; retains V8.8.3 AI Do‘st UI and changes provider in `/api/friend` | AI Do‘st remains present; Tutor/TTS remain OpenAI-based |
| Preserve V8.8.2, V8.8.3, V8.8.4 originals | 2026-12-13 | Reproducibility and rollback | Original ZIPs kept under `backups/source_archives/` |
| Do not implement V10 scope in Phase 0 | 2026-12-13 | Master brief explicitly requires audit first | Roadmap only; no false completion claims |
| No production deployment | 2026-12-13 | Explicit approval gate | Staging verification still required |
