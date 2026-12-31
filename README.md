# Dakiya

Dakiya is a privacy-first AI email agent. It reads your inbox, sorts each email, flags what's urgent and drafts replies, using an AI model that runs on your own computer.

- **It never sends email.** Replies are saved to your Drafts for you to check and send.
- **It never deletes email.** It only adds labels.
- **It never stores email bodies.** The database holds only details such as sender, subject and time.

> **Status:** early build. Only the folder structure exists so far, so the run commands below won't work until each part is built. See [docs/PLAN.md](docs/PLAN.md) for the task list.

## Parts

| Folder | What it does | Built with | Address | Plan phase |
|---|---|---|---|---|
| `agent-service/` | All AI work: sort, summarise, draft | Python, FastAPI | http://127.0.0.1:8001 | 1 |
| `backend/` | Mailbox access, rules, queue, database, API | Node.js, NestJS | http://localhost:3002/api/v1 | 2 |
| `frontend/` | The agent console | React, Vite, Tailwind | http://localhost:5173 | 3 |
| `docs/` | Plan and other documents | | | |

Only `agent-service` talks to the AI model, which Ollama serves at http://localhost:11434.

## What you need

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) 24, which includes npm
- [Python](https://www.python.org/downloads/) 3.14
- [Ollama](https://ollama.com/download), with about 10 GB of free disk space for the default model

## Setup

Run these once, starting from the folder where you want the project.

### 1. Get the code and the model (all systems)

```
git clone https://github.com/Kartik1328/dakiya.git
cd dakiya
ollama pull gemma4:e4b
ollama run gemma4:e4b "Reply with one word: ready"
```

If the model is slow or runs out of memory, pull `gemma4:e2b` instead and set `OLLAMA_MODEL=gemma4:e2b` in `agent-service/.env`.

### 2. Install each part

Run the block for your system from the repo root.

**macOS / Linux**

```bash
cd agent-service
python3.14 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

cd ../backend
npm install
cp .env.example .env

cd ../frontend
npm install
cp .env.example .env
```

**Windows (PowerShell)**

```powershell
cd agent-service
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env

cd ..\backend
npm install
Copy-Item .env.example .env

cd ..\frontend
npm install
Copy-Item .env.example .env
```

If PowerShell blocks the activate script, run `Set-ExecutionPolicy -Scope Process RemoteSigned` and try again. It applies only to that window.

**Windows (Git Bash)**

```bash
cd agent-service
py -3.14 -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
cp .env.example .env

cd ../backend
npm install
cp .env.example .env

cd ../frontend
npm install
cp .env.example .env
```

### 3. Fill in the `.env` files

Set your own values in each `.env`. These files hold secrets and are ignored by git, so never commit them.

## Run

Make sure Ollama is running, then open three terminals at the repo root.

**Terminal 1: agent-service**

Activate the virtual environment for your system:

| System | Command |
|---|---|
| macOS / Linux | `source .venv/bin/activate` |
| Windows (PowerShell) | `.\.venv\Scripts\Activate.ps1` |
| Windows (Git Bash) | `source .venv/Scripts/activate` |

```
cd agent-service
# activate the virtual environment here
uvicorn app.main:app --host 127.0.0.1 --port 8001
```

**Terminal 2: backend**

```
cd backend
npm run start:dev
```

**Terminal 3: frontend**

```
cd frontend
npm run dev
```

Then open http://localhost:5173.
