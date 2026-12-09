# CareNavigator: voice-first agentic healthcare coordination (prototype)

GENISYS '27, Problem Statement 03. **Team X**: Somil, Naitik Verma, Tanush Sharma, Parth Sahany.

Administrative help only. No diagnosis, prescriptions, treatment advice or emergency triage. Synthetic data only. Not a real provider or emergency service.

## Architecture
```a
Web app (Next.js) / WhatsApp webhook  ->  FastAPI  ->  LangGraph orchestrator
intake -> route -> search -> [PATIENT APPROVAL: graph pauses] -> book -> verify -> remind
            |          |                                  |         \-> unavailable: back to search (re-plan)
            |          \-> no slots: escalate             \-> uncertain: escalate (never claims success)
            \-> clinical question: escalate (rule-based, the LLM cannot switch this off)
Agents (backend/app/agents.py): Intake, Appointment, Info Retrieval, Reminder, Verification & Recovery, Human Escalation
State: SQLAlchemy -> SQLite (default) or PostgreSQL. Audit log is hash-chained. LLM: Gemini or Claude behind backend/app/llm.py.
```
Key guarantees, enforced in code:
- **No duplicate bookings:** idempotency key plus a unique (provider, date, time) constraint in the database.
- **Verify before retry:** after a timeout the Verification Agent checks the system of record before anything is retried.
- **Honest failure:** if status cannot be verified the system escalates instead of claiming success.
- **Approval gate:** the graph is compiled with `interrupt_before=["book"]`, so nothing is booked until the patient says yes.

## Run it
Needs Python 3.10+ and Node 18+.
```bash
# backend
cd backend && python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp ../.env.example .env          # optional; works with no keys
uvicorn app.main:app --reload    # http://localhost:8000/docs
pytest -q tests                  # chaos tests: timeouts, slot taken, duplicates, audit tampering

# frontend (second terminal)
cd frontend && npm install && npm run dev    # http://localhost:3000

# optional Postgres (pgvector image): docker compose up -d db, then set DATABASE_URL in backend/.env
```
Demo: "Mujhe next week Delhi mein appointment book karni hai." then answer "General physician" and "Morning", then confirm. Pick a demo failure in the dropdown before the first message to see recovery. Try "Which medicine should I take?" for escalation.

## Real vs simulated vs not built yet
| Real in this repo | Simulated | Not built yet |
|---|---|---|
| LangGraph orchestration, approval pause, re-plan and escalation edges | Provider directory and slots | pgvector embeddings (retrieval is keyword-scored) |
| Idempotent booking, verify-before-retry, DB constraints | Booking and notification APIs, fault injection | Tailwind (frontend uses plain CSS) |
| Rule-based safety flag, hash-chained audit log | Clinic documents, human escalation queue | WhatsApp voice notes (STT), phone-call agent |
| Gemini/Claude parser with rule fallback, WhatsApp text webhook | Reminder delivery | Care Circle, reschedule/cancel, auth, Langfuse tracing |

**Status:** written in an environment without package access, so only syntax was checked. Install, run `pytest`, and fix any import or version issues before demoing. Check current model names (`LLM_MODEL`) and WhatsApp policy: bots must stay task-specific (appointments).

## Put it on GitHub
```bash
git init && git add . && git commit -m "CareNavigator prototype" && git branch -M main
git remote add origin <your-repo-url> && git push -u origin main
```
