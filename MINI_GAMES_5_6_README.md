# Mini Games 5 & 6 — Premium UI update

The project package includes the previous complete War Word Battle V10 Global Premium Phase 0 Groq source, with Mini Games 5 and 6 integrated into the same application.

## Included games
- **Juftini top** — match five English words with their Uzbek translations. Correct matches are highlighted; completing the round awards XP and coins.
- **Yashirin so‘z** — identify English words from Uzbek translations. Players can reveal letters as hints; correct answers award XP and coins.

## Visual update
- Premium navy/blue arena panels with gold accents.
- Highlighted mini-game tiles on the home menu.
- Responsive cards and input controls for mobile and desktop.
- Clear progress, score, attempts, feedback, and completion states.
- Reduced-motion preference and visible keyboard focus states.

Both games use the app's existing vocabulary and save state. They run locally in the browser and do not require an AI API call.

## Validation
- Inline JavaScript syntax checked with Node.js.
- Browser smoke test opened both games; 10 matching cards and the hidden-word input rendered successfully.
- No browser page errors observed during the smoke test.
- This does not constitute a production deployment or a full backend/AI/Telegram integration test.
