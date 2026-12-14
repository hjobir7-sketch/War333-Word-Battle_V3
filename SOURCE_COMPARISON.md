# Source comparison — supplied archives

- V8.8.2 -> V8.8.3: `server.js`, `index.html` and `README_V8_8_3_AI_DOST.txt` differ. V8.8.3 introduced AI Do‘st frontend plus `/api/friend` endpoint using OpenAI (`OPENAI_API_KEY`).
- V8.8.3 -> V8.8.4: only `server.js` and `README_V8_8_4_GROQ.txt` differ. The `/api/friend` provider changes to `GROQ_API_KEY`, `GROQ_MODEL`, Groq-compatible endpoint and default model `openai/gpt-oss-120b`.
- `index.html`, `package.json`, `words.json`, `words.csv`, `render.yaml`, `.node-version` and `assets/warword_knight_castle.jpg` are byte-identical between V8.8.3 and V8.8.4.
- Root application files in this bundle are unmodified extracts from V8.8.4. Historical archive ZIPs remain byte-for-byte backups.
