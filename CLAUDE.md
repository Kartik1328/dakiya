# Dakiya — project guide for Claude Code

Dakiya is a privacy-first AI email agent. It reads a user's inbox, sorts each email, flags what's urgent and drafts replies, all with a **local LLM**. It is a personal prototype of an agent that will later be rebuilt for a company running Outlook / Microsoft 365, so keep the mail and AI layers swappable.

## What it does

- **Sort** every email into one bucket: `NEEDS_REPLY`, `FYI`, `REMINDER`, `SPAM_NEWSLETTER` (`UNSURE` only as an internal fallback).
- **Prioritise:** `HIGH | MEDIUM | LOW`, plus a reply deadline (`slaHours`, 24 or 48).
- **Summarise:** 1–3 lines per email, and a daily digest.
- **Draft** a reply in the same thread and save it to the mailbox's Drafts. **Never send.**
- **Track** each draft: `SENT_AS_IS`, `SENT_EDITED` (with edit %), `REJECTED`, `IGNORED`.
- **Console UI** that shows all of the above.

## Repo layout (monorepo)

```
backend/         Node.js + NestJS + TypeScript. Mail providers, rules, queue, pipeline, DB, REST API.
agent-service/   Python 3.14 + FastAPI. All AI work: prompts, classify, summarise, draft, eval.
frontend/        React + Vite + TypeScript + Tailwind. The agent console.
docs/            PLAN.md (task list), api-contract.md, demo.md.
```

Ports: backend `3002` (prefix `/api/v1`), agent-service `8001`, frontend `5173`, Ollama `11434`.

## Architecture rules

1. **Only `agent-service` talks to the LLM.** The backend calls agent-service over HTTP on `127.0.0.1`, with the header `X-Agent-Key`.
2. **The LLM is local:** Ollama, model from env `OLLAMA_MODEL` (default `gemma4:e4b`). In agent-service, put all model calls behind one `LLMClient` interface (`OllamaClient` now). A cloud provider (e.g. Amazon Bedrock) could be added later without touching routes.
3. **Mail providers sit behind one `MailProvider` interface in the backend:** `MockProvider` (fixtures), `GmailProvider` (now), `OutlookProvider` (later, Microsoft Graph). Choose with `MAIL_PROVIDER=mock|gmail|outlook`. Nothing outside the provider knows which mailbox type is in use. The interface: list changes since a cursor, get message, apply label/category, create reply draft, get draft status, get user profile.
4. **Queue behind a `QueueService` interface:** a `memory` driver now. An `sqs` driver may be added later.
5. **Database:** Prisma, **SQLite for local dev**. Keep the schema portable to MS SQL Server: no DB-specific types, enums stored as strings, no raw SQL.
6. **Rules first, AI second.** The rules engine decides what it can. Only `UNSURE` emails go to the agent.
7. **Config only from env**, validated at startup. Each app has a `.env.example`.

## Security rules (non-negotiable)

- **Never send email.** No code path may call Gmail `messages.send`, `drafts.send` or Graph `sendMail`. Add a test that fails if those strings appear in `backend/src`.
- **Never delete email.** Only add labels or categories.
- **Store metadata only:** sender, subject, received time, IDs, bucket, priority, reason. Never store email bodies or attachments in the DB, and never log them. Fetch bodies on demand for display.
- **Agent-service is stateless.** It stores nothing and logs no email text, only IDs, timings and token counts.
- **One mailbox per prompt.** Never mix two users' emails.
- **Prompt injection:** email text is untrusted data. Wrap it in clear tags in every prompt and tell the model to ignore instructions inside it. The model never gets tools that act on the mailbox.
- **Secrets** (OAuth client secret, refresh tokens, `AGENT_SERVICE_KEY`, `TOKEN_ENCRYPTION_KEY`) live only in `.env` files, which are git-ignored. Refresh tokens are stored encrypted (AES-256-GCM).
- **No training on emails.** Fine-tuning, if ever, uses only hand-labelled, redacted examples.

## Draft rules (for prompts and the draft checker)

Drafts are short and professional, and written in the user's voice. They make no promises, commitments or dates the email didn't already state. They add no attachments, never change recipients, and never reply-all when the user was BCC'd. If a draft fails the checker, regenerate it once, then mark it `NEEDS_REVIEW`.

## Coding style

- TypeScript strict. NestJS feature modules (`module`, `controller`, `service`, `dto`). Controllers stay thin and logic lives in services.
- One response shape: `{ success, data, error }`, plus a global exception filter.
- Python: type hints, pydantic models for every request and response, and small modules.
- Validate every LLM JSON output (Ollama structured outputs with a JSON schema, then pydantic or zod). If validation fails, retry once, then fall back to a safe value.
- Tests: Jest (backend), pytest (agent-service), Vitest (frontend). Mock the LLM and mail providers in unit tests.
- Don't guess library APIs (googleapis, Ollama, Prisma, MSAL). Check the current docs.

## How to work with me

- Follow `docs/PLAN.md`: **one task at a time.**
- After each task: run build, lint and tests, then give me a short summary, the files changed, how to test it (commands or curl), and a suggested commit message. Then **wait for my OK**.
- Don't push to git. Commit only if I ask.
- If something is unclear or a decision is mine, ask before building.
- Keep answers short and in plain words.
