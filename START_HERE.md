# Start here

## 1. Put the files in your repo

- `CLAUDE.md` goes in the repo root. Claude Code reads it automatically.
- `docs/PLAN.md` goes in a `docs` folder.
- Keep this file, or delete it once you've started.

## 2. Check Ollama

```
ollama list
ollama run gemma4:e4b "Reply with one word: ready"
```

If it's slow or runs out of memory, pull `gemma4:e2b` and set `OLLAMA_MODEL=gemma4:e2b` later.

## 3. First prompt for Claude Code

Open the repo folder in a terminal, run `claude`, and paste:

> Read CLAUDE.md and docs/PLAN.md. We're building Dakiya step by step. Start with Task 0.1, then stop and wait for my OK. Don't push to git.

After each task, check the result, then reply "ok, next" (or tell it what to fix).

## 4. Before Phase 4 (Gmail): Google Cloud setup, about 10 minutes, free

1. Go to console.cloud.google.com and create a project called "Dakiya".
2. APIs & Services → Library → enable the **Gmail API**.
3. OAuth consent screen → External → app name "Dakiya" → add your Gmail address as a **Test user**.
4. Credentials → Create credentials → **OAuth client ID** → type **Web application**:
   - Authorised redirect URI: `http://localhost:3002/api/v1/auth/google/callback`
5. Copy the **Client ID** and **Client secret** into `backend/.env`:
   ```
   MAIL_PROVIDER=gmail
   GOOGLE_CLIENT_ID=...
   GOOGLE_CLIENT_SECRET=...
   GOOGLE_REDIRECT_URI=http://localhost:3002/api/v1/auth/google/callback
   ```
6. Never commit `.env`. You can remove Dakiya's access anytime: Google Account → Security → Third-party connections.

## Running order (once built)

1. Ollama is running (it starts with Windows).
2. `agent-service`: activate the venv, then `uvicorn app.main:app --host 127.0.0.1 --port 8001`
3. `backend`: `npm run start:dev`
4. `frontend`: `npm run dev` → open http://localhost:5173
