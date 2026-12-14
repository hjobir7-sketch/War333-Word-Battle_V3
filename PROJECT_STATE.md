# PROJECT STATE

- **Target product:** WAR WORD BATTLE V10.0 Global Premium Edition
- **Current source baseline:** V8.8.4 Groq AI Do‘st
- **Starting backup:** V8.8.2 Image Fix
- **Package phase:** PHASE 0 — FULL PROJECT AUDIT
- **Git branch:** not created in exported ZIP
- **Commit:** not available in ZIP; no Git metadata provided
- **Release tag:** not created
- **Completed:** archive integrity/comparison; baseline selection; original archive backup; SHA-256 manifest; Node server syntax; inline JavaScript syntax; JSON/CSV/CSS static parse; audit/handoff documents
- **Changed application source:** none; app root files extracted unchanged from V8.8.4. Added audit/config docs only.
- **Test results:** see `TEST_RESULTS.md`; `ws` dependency is not installed in audit runtime, so server runtime and live tests are blocked/not tested.
- **Open P1:** auth/Telegram verification, WebSocket identity/room integrity, AI abuse limits/timeouts, authoritative economy/persistence.
- **Open P2:** tests/lockfile, request validation/error handling, modularization, content QA, headers/observability.
- **Blocked:** live Groq/OpenAI calls; Render staging access; browser/Telegram device testing; multi-client WebSocket and load/security testing.
- **Next exact task:** create an isolated V8.9 audit-fix branch; add repeatable tests and address WWB-001–WWB-005 after owner approves Phase 1.
- **Run locally:** `npm install`, copy `.env.example` to `.env`, set `GROQ_API_KEY`, then `npm start`.
