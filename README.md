# CareNavigator

**A voice-first, agentic healthcare coordination assistant that books appointments, verifies every outcome, and hands off to a human when it should.**

Built for **GENISYS '27** (E-Cell, MNIT Jaipur), Problem Statement 03. Team X: Somil, Naitik Verma, Tanush Sharma, Parth Sahany.

> **Demonstration prototype.** It uses synthetic data only and is not a real healthcare provider, hospital integration or emergency service. It never diagnoses, prescribes or recommends treatment. In an emergency, call 112.

---

## Why this exists

Booking care is an administrative maze: phone tag, repeated details, unclear preparation instructions, and no confirmation that a booking actually exists. FAQ bots answer questions but cannot finish a multi-step task, check that it worked, or recover when a system times out.

CareNavigator treats the whole job as a workflow:

> understand → plan → delegate → execute → **verify** → re-plan, with a human approving every booking and taking over whenever the request is clinical or uncertain.

## What it does

- Understands requests in **English, Hindi and Hinglish** (text, and browser speech recognition where supported).
- Asks for missing details instead of guessing, then finds matching slots.
- **Pauses for the patient's explicit approval** before anything is booked.
- Books through a simulated clinic API, then **verifies** the booking in the system of record.
- Recovers from timeouts, taken slots and unverifiable status **without creating duplicates**.
- Creates reminders and answers preparation questions from clinic documents, **always citing the source**.
- Escalates clinical questions and unresolved problems to a human, and logs everything in a **tamper-evident audit log**.

## Architecture

```mermaid
flowchart TD
    U[Patient: web chat / voice / WhatsApp text] --> API[FastAPI]
    API --> I[Intake Agent: parse intent and details]
    I -->|clinical or out of scope| H[Human Escalation Agent]
    I -->|preparation question| R[Info Retrieval Agent]
    I -->|details missing| ASK[Ask a follow-up question]
    I -->|ready| S[Appointment Agent: search and match slots]
    S -->|no slots| H
    S --> A{{Patient approval: graph pauses}}
    A -->|yes| B[Appointment Agent: book]
    B --> V[Verification and Recovery Agent]
    V -->|confirmed| REM[Reminder Agent]
    V -->|slot taken: re-plan| S
    V -->|status unknown| H
    REM --> DONE[Verified booking ID returned]
    DB[(SQLite or PostgreSQL<br/>appointments, reminders, escalations, audit log)] --- V
```

**The agents** (`backend/app/agents.py`)

| Agent | Responsibility |
|---|---|
| Intake | Extracts intent and details, flags clinical requests with deterministic rules |
| Appointment | Searches the provider directory, matches slots, submits bookings |
| Information Retrieval | Returns clinic-approved instructions with their source, or says it has none |
| Reminder | Creates reminders after a verified booking |
| Verification and Recovery | Checks the system of record, decides between "exists", "retry" and "escalate" |
| Human Escalation | Creates an escalation request with the relevant context |

The orchestrator is a **LangGraph** state graph (`backend/app/graph.py`) with a shared state, conditional routing, and a pause before booking.

### Guarantees enforced in code

| Guarantee | How |
|---|---|
| No duplicate bookings | Idempotency key plus a unique `(provider, date, time)` constraint in the database |
| Verify before retry | After a timeout, the system checks whether the booking exists before retrying anything |
| Never claim unverified success | If status cannot be verified, it stops and escalates |
| Patient approval | The graph is compiled with `interrupt_before=["book"]`, so booking cannot run before a "yes" |
| Clinical boundary | Rule-based check that the LLM cannot switch off; emergencies only get "call 112" |
| Tamper evidence | Audit entries are hash-chained; editing one is detected |

## Tech stack

| Layer | Choice |
|---|---|
| Orchestration | LangGraph |
| Backend | FastAPI (Python 3.10+) |
| Data | SQLAlchemy on SQLite (default) or PostgreSQL (`docker-compose.yml` uses the pgvector image) |
| LLM | Gemini or Claude behind `backend/app/llm.py`, with a rule-based fallback |
| Frontend | Next.js, React, TypeScript |
| Voice | Browser Web Speech API |
| Messaging | WhatsApp Cloud API (text webhook) |

## Quick start

You need **Python 3.10+** and **Node.js 18+ (LTS)**. No API keys are required.

**1. Backend** (terminal 1)

```bash
cd backend
python -m venv .venv
# Windows:      .venv\Scripts\activate
# Mac / Linux:  source .venv/bin/activate
pip install -r requirements.txt
pytest -q tests                  # automated chaos tests
uvicorn app.main:app --reload    # API docs at http://localhost:8000/docs
```

**2. Frontend** (terminal 2)

```bash
cd frontend
npm install
npm run dev                      # http://localhost:3000
```

**Optional:** run PostgreSQL with `docker compose up -d db` and set `DATABASE_URL` in `backend/.env` (see `.env.example`).

## Try the three demo scenarios

**1. Successful booking**
1. Send: `Mujhe next week Delhi mein appointment book karni hai.`
2. It asks for the service and time of day. Reply: `General physician, morning`.
3. It proposes a slot. Click **Confirm booking**.
4. You get a booking ID. The timeline shows the booking, its verification and the reminder.

**2. Failure and recovery**
1. Pick a failure in the dropdown, for example **Timeout, booking was created**.
2. Send: `Book a general physician in Delhi next week morning`, then confirm.
3. Watch the timeline: timeout, status check, "EXISTS: no retry, no duplicate".

| Dropdown option | Expected behaviour |
|---|---|
| Timeout, booking was created | Verification finds it, confirms it, creates no second booking |
| Timeout, booking not created | Verification finds nothing, retries once, verifies again |
| Slot taken | Nothing booked; a new proposal is offered for approval |
| Status unverifiable | Stops, never claims success, escalates to a human |

**3. Clinical question**
Send: `Which medicine should I take?` The assistant declines, explains its scope, and creates an escalation request.

## Automated tests

`backend/tests/test_recovery.py` covers: a normal booking, a timeout where the booking was created (no duplicate), a timeout where it was not (single retry), unverifiable status (no false confirmation), a taken slot (alternatives offered), idempotent repeat requests, the rule-based clinical flag, and audit-log tampering detection.

```bash
cd backend && pytest -q tests
```

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/health` | Liveness check |
| POST | `/chat` | `{session_id, text, fault?}` returns `{reply, status, pending_approval, events}` |
| GET | `/appointments` | Stored bookings |
| GET | `/audit` | Latest audit entries and whether the hash chain is valid |
| GET, POST | `/webhook/whatsapp` | WhatsApp Cloud API verification and incoming text messages |

Try it without the frontend: open `http://localhost:8000/docs`, choose **POST /chat**, click **Try it out**.

## Configuration

Copy `.env.example` to `backend/.env`. Everything is optional.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Defaults to local SQLite; set a `postgresql+psycopg2://...` URL for Postgres |
| `LLM_PROVIDER` | `none` (default), `gemini` or `anthropic` |
| `LLM_MODEL` | Model name to use; check the provider's current docs |
| `GEMINI_API_KEY`, `ANTHROPIC_API_KEY` | Provider keys, kept server-side only |
| `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_ID` | WhatsApp Cloud API (Meta's free test number works) |

The LLM only extracts fields. If it is unavailable, the rule-based parser takes over.

## Project structure

```
carenavigator/
├── backend/
│   ├── app/
│   │   ├── main.py       FastAPI routes, session handling, WhatsApp webhook
│   │   ├── graph.py      LangGraph orchestrator and routing
│   │   ├── agents.py     Agent functions and the simulated booking API
│   │   ├── llm.py        Gemini / Claude wrapper and rule-based parser
│   │   ├── db.py         Models, hash-chained audit log
│   │   └── data.py       Synthetic providers and clinic documents
│   ├── tests/test_recovery.py
│   └── requirements.txt
├── frontend/             Next.js chat UI with voice input and live agent timeline
├── docker-compose.yml    Optional PostgreSQL (pgvector image)
└── .env.example
```

## What is real, simulated and not built yet

| Real | Simulated | Not built yet |
|---|---|---|
| LangGraph orchestration with approval pause, re-plan and escalation edges | Provider directory and slots | pgvector embeddings (retrieval is keyword-scored today) |
| Idempotent booking, verify-before-retry, database constraints | Booking API and fault injection | Care Circle (caregiver consent) |
| Rule-based safety flag, hash-chained audit log | Clinic documents and escalation queue | Reschedule and cancel |
| Gemini/Claude parser with rule fallback | Reminder delivery | WhatsApp voice notes, phone-call voice agent |
| WhatsApp text webhook | | Tailwind styling, Langfuse tracing, authentication |

## Safety and privacy

- Administrative help only: no diagnosis, prescriptions, treatment advice or emergency triage.
- Every booking needs explicit patient confirmation.
- Only the details needed to book are collected, and all data is synthetic.
- Answers come from retrieved clinic documents with their source shown; if none exists, the assistant says so and offers a human.
- API keys stay on the server.

## Limitations

- The booking service, directory, reminders and escalation desk are simulated.
- Hindi and Hinglish parsing without an LLM key is keyword-based and limited.
- Sessions are held in memory, so they reset when the server restarts.
- WhatsApp bots must stay task-specific (appointments); open-ended medical chat is not allowed by the platform.

## Roadmap

1. Care Circle with revocable consent, reschedule and cancel.
2. pgvector-backed retrieval over clinic documents.
3. WhatsApp voice notes with Indic speech-to-text, then a phone-call agent.
4. Real clinic data through a pilot clinic's calendar or API.
5. Tracing with Langfuse and an evaluation suite across English, Hindi and Hinglish.

## Troubleshooting

| Problem | Fix |
|---|---|
| `python` / `npm` not recognized | Install Python (tick "Add to PATH") or Node.js LTS, then reopen the terminal |
| `uvicorn` not recognized | Activate the virtual environment first |
| Chat shows "Failed to fetch" | The backend isn't running, or the frontend isn't on port 3000 |
| `langgraph` import errors | `pip install -U langgraph` |

## Acknowledgements

Built with FastAPI, LangGraph, SQLAlchemy, Next.js and React. Uses the browser's Web Speech API and, optionally, the Gemini or Claude APIs and the WhatsApp Cloud API. All clinics, doctors, phone numbers and documents in this repository are fictional.
