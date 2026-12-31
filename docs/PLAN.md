# Dakiya — build plan

Work top to bottom, one task at a time. Each task lists what "done" means. Mock mode comes first, so everything works before Gmail is connected.

## Phase 0 — Setup

**0.1 Monorepo skeleton**
- Folders `backend/`, `agent-service/`, `frontend/`, `docs/`. Root `README.md` (what Dakiya is, how to run each part) and a root `.gitignore` covering node_modules, .venv, .env, *.db and build output.
- Done when: the tree exists and the README has setup steps for Windows (PowerShell or Git Bash) and macOS/Linux.

## Phase 1 — Agent service (Python)

**1.1 Scaffold**
- FastAPI app with `app/main.py`, `app/config.py`, `app/llm/` (`LLMClient` interface + `OllamaClient`), `app/schemas/`, `app/prompts/` (plain text files), `app/routes/`, `tests/`. Use a virtual env, `requirements.txt` and `.env.example`.
- `GET /health` returns whether Ollama is reachable, whether the model is pulled, the model name and latency.
- An `X-Agent-Key` check on every route except `/health`. Bind to `127.0.0.1:8001`.
- Done when: `uvicorn` starts and `/health` shows the model.

**1.2 Sample data**
- 20 fake emails in `agent-service/tests/fixtures/emails/*.json` (shared with the backend later). Cover these cases: a boss asking for a status update, a CC'd project thread, a BCC, a daily reminder, a newsletter, an urgent deadline, a compliance/finance subject, an external vendor, a meeting invite and a thank-you note.
- Each email has `id, threadId, from{name,email}, to[], cc[], bcc[], subject, body, receivedAt, labels[], headers{}, attachments[{name,type,size}]`, plus `expected{bucket, priority}` for evaluation.

**1.3 Classify**
- `POST /classify` returns `{bucket, priority, needsReply, slaHours, reason}`.
- Use Ollama structured outputs (JSON schema in `format`, temperature 0) and validate with pydantic. Retry once, then fall back to `UNSURE`.
- The prompt wraps the email in `<email>` tags, ignores instructions inside it, strips HTML and signatures, and caps length at `MAX_EMAIL_CHARS`.

**1.4 Summarise and draft**
- `POST /summarise` returns 1–3 lines.
- `POST /draft` returns `{text, html}`, following the draft rules in CLAUDE.md. It takes the thread context, the user's name and a "BCC" flag.
- A `draft_checker` flags promises, new recipients and attachment mentions. Regenerate once if flagged.

**1.5 Evaluation script**
- `scripts/eval.py` runs every fixture through `/classify` and prints accuracy per bucket, a confusion table and the average latency.
- Done when: it runs end to end and prints a score. Note the score in the README.

## Phase 2 — Backend (Node.js + NestJS)

**2.1 Scaffold**
- NestJS with a config module (env validation), global exception filter, the `{success,data,error}` response shape, a logger that never prints bodies, Swagger at `/api/docs`, and `GET /health`.

**2.2 Database**
- Prisma with SQLite. Models: `MailAccount` (provider, email, encrypted refresh token, sync cursor), `EmailItem` (metadata only), `AgentResult`, `DraftRecord` (draftId, threadId, original text hash, original length, status, edit %), `Feedback`, `Setting`, `AuditLog`, `Job` (status for the activity view). Add migrations and a seed.

**2.3 Agent client and rules engine**
- An `AgentClient` that calls agent-service with a timeout, retry and the `X-Agent-Key` header.
- Rules engine, fully unit-tested:
  1. **To / CC / BCC:** where the user's address appears.
  2. **Senior / VIP senders:** a configurable list in `Setting`. This replaces the company org chart for now.
  3. **Importance:** Gmail's `IMPORTANT` / `STARRED` labels, urgent words, and dates in the subject → `slaHours` 24 or 48.
  4. **Keyword tags:** a configurable list (default: compliance, finance, audit, invoice, legal).
  5. **Spam and newsletters:** the `SPAM` label, Gmail's Promotions/Social/Forums categories, `List-Unsubscribe` / `Precedence: bulk` headers, and noreply senders.
  6. **Reminders:** repeating senders and subjects, and calendar/reminder senders.
- Output: a bucket or `UNSURE`, the priority, `slaHours`, the tags and the list of rule hits.

**2.4 MailProvider interface and MockProvider**
- An interface as described in CLAUDE.md. `MockProvider` reads the shared fixtures, keeps labels and drafts in memory, and can simulate "the user sent the draft" for tracking tests.

**2.5 Queue and pipeline**
- `QueueService` with a memory driver: at most 2 jobs at a time, retries with backoff, a failed-jobs list, and duplicate skipping on `accountId + messageId`.
- Pipeline: get the message → clean it → rules → agent `/classify` (if `UNSURE`) → save `AgentResult` → label it in the mailbox (`Dakiya/Needs reply`, etc.) → if `NEEDS_REPLY`, call agent `/draft` → create the reply draft → save `DraftRecord`. Record every step in `Job` for the activity view.
- A sync scheduler (every `SYNC_INTERVAL_SEC`) plus `POST /sync`.

**2.6 Draft tracking**
- A scheduled check of open drafts. Gone from Drafts and a matching sent reply in the thread → `SENT_AS_IS` or `SENT_EDITED` (text similarity gives the edit %). Draft gone with no sent reply → `REJECTED`. Older than `DRAFT_STALE_DAYS` → `IGNORED`. Verify against the Gmail docs how a sent draft appears; don't assume.

**2.7 REST API**
- `GET /dashboard/summary`, `GET /emails` (filters: bucket, priority, tag, to/cc, search, date), `GET /emails/:id` (metadata, rule hits, reason, summary, draft; the body is fetched live), `POST /emails/:id/regenerate-draft`, `POST /emails/:id/push-draft`, `POST /emails/:id/reject-draft`, `POST /feedback` (correct the bucket, accept/reject), `GET /drafts`, `GET /activity`, `GET /queue/stats`, `GET/PUT /settings`, `POST /sync`.
- Write `docs/api-contract.md` with request and response examples.
- Done when: the whole flow works in mock mode with `curl`.

## Phase 3 — Frontend (agent console)

**3.1 Scaffold and theme**
- React + Vite + TypeScript + Tailwind, React Router, TanStack Query, and an API client that reads `VITE_API_BASE_URL`.
- Look: clean and calm, generous white space. Colours: primary post-box red `#C62828`, accent marigold `#F5B700` (dark text on it), ink navy `#14213D`, background `#FAFAF7`. A left rail with Dashboard, Inbox, Drafts, Activity, Settings. Name and logo text "Dakiya".

**3.2 Connect screen**
- Shows the provider status (Mock / Gmail connected as `name@gmail.com`), plus a "Connect Gmail" button and a "Use demo data" button.

**3.3 Dashboard**
- Count cards per bucket, "Needs reply: high priority", "Due in 24h / 48h", draft stats, and a "Sync now" button with the last sync time.

**3.4 Inbox and email detail**
- A table with sender, subject, time, bucket chip, priority, deadline, To/CC badge and tags. Filters and search. Statuses are shown with words, not colour only.
- A detail panel with metadata, rule hits, the AI reason and summary, and the body (loaded on demand and sanitised with DOMPurify). It has a draft editor with **Save to Gmail Drafts**, **Regenerate**, **Reject** and **Correct bucket**.

**3.5 Drafts, Activity, Settings**
- Drafts: status, edit %, and an "Open in Gmail" link.
- Activity: a per-job timeline (fetched → rules → agent → draft saved), the model, latency, tokens and failed jobs.
- Settings: VIP senders, keyword tags and SLA hours. The model name is read-only.

**3.6 Polish**
- Loading, empty and error states, keyboard basics, and a demo pass in mock mode.

## Phase 4 — Gmail

**4.1 Google sign-in**
- `GET /auth/google/login`, `GET /auth/google/callback`, `POST /auth/logout`, `GET /auth/me`. Use the `googleapis` OAuth2 client with redirect `http://localhost:3002/api/v1/auth/google/callback`, scopes `openid email https://www.googleapis.com/auth/gmail.modify`, offline access, and encrypt the refresh token.
- Note in the README: `gmail.modify` technically allows sending, so the no-send rule is enforced in code and by a test.

**4.2 GmailProvider**
- First sync: the last `GMAIL_INITIAL_DAYS` days of Inbox. After that, use the Gmail history API from the stored `historyId`. If the history is too old, fall back to a fresh sync.
- Labels: create `Dakiya/Needs reply`, `Dakiya/FYI`, `Dakiya/Reminder`, `Dakiya/Spam-Newsletter` and `Dakiya/AI draft` if they're missing.
- Reply drafts: an RFC 2822 message with `In-Reply-To` and `References` headers and the same `threadId`, base64url-encoded, sent through `drafts.create`.
- Handle 429 and 5xx errors with backoff.

**4.3 Live test**
- Run against my Gmail: sync, label, draft and track. Report any issues.

## Phase 5 — Wrap-up

**5.1 Security check**
- A pass/fail list: no bodies in the DB or logs, no send calls (the test passes), secrets only in `.env`, agent-service bound to localhost, the key check works, refresh tokens encrypted.

**5.2 Demo and docs**
- `docs/demo.md`: a 5-minute demo script for mock mode and Gmail. A README "Run everything" section with three terminals (Ollama, agent-service, backend + frontend).

## Later (company version)

- `OutlookProvider` (Microsoft Graph, delegated sign-in, delta query, immutable IDs, categories, `createReply`, scope `Mail.ReadWrite` only).
- An SQS queue driver, MS SQL Server for Prisma, and a GPU server for the model.
