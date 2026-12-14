# DEPLOYMENT GUIDE

## Requirements

- Node.js 22.16.0 (project `.node-version`); package engine declares `>=20`.
- npm; install dependencies with `npm install`.
- Render service definition in `render.yaml`.

## Local

1. Copy `.env.example` to `.env`.
2. Add `GROQ_API_KEY` to enable AI Do‘st.
3. Add `OPENAI_API_KEY` only when using AI Tutor/TTS.
4. Run `npm install`, then `npm start`.
5. Open local app at `http://localhost:3000`.

## Render

Set environment variables in Render dashboard; never put secret values in GitHub. For AI Do‘st add key `GROQ_API_KEY` and the new secret as value. Optional `GROQ_MODEL` may override default model. `OPENAI_API_KEY` is separate for Tutor/TTS.

Deploy this archive only after confirming GitHub root files match the archive. This document does not confirm that any current Render service has deployed this code. Production deployment requires the owner's approval.
