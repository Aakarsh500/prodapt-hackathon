# VentureArena AI

**Build a pitch that survives investor scrutiny.**

VentureArena AI is a voice-first startup pitch coach that turns founder interviews, surveys, documents, calculations, and rehearsal transcripts into an evidence-backed investor story. The seeded QueueLess Health demo is complete without provider credentials and deliberately includes a ₹100 crore SOM claim that the deterministic engine recalculates as ₹10.08 crore.

> QueueLess Health, its founders, customers, and every seeded record are fictional demo data.

## What works

- Premium responsive pitch-readiness dashboard.
- Voice discovery room with listening/muted/fallback states, live transcript, text fallback, and confirmable Startup Canvas.
- Evidence Vault with safe CSV import, upload allowlist/size checks, filename sanitization, PII states, source deletion, and Google connector boundary.
- Survey Intelligence calculated from 34 real seeded CSV rows; qualitative findings open exact source response IDs.
- Claim–Evidence relationship view with six statuses and explicit evidence-strength explanations.
- Deterministic TAM/SAM/SOM and unit-economics calculators with formulas, zero guards, and sensitivity warnings.
- Editable 13-slide deck preview, audience modes, version semantics, evidence warnings, and honest JSON/Markdown export.
- Investor Arena with five personas, five difficulties, interruption/mute controls, text fallback, and a memorable market-size challenge.
- Weighted forensic score report with transcript evidence, delivery statistics, and five prioritized actions.
- Privacy controls for consent, retention, redaction, session deletion, project ownership, and audit events.
- FastAPI endpoints, SQLAlchemy normalized model, Alembic pgvector migration, D1/R2 deployment bindings, OpenAI structured-output provider, Google OAuth boundary, and LiveKit agent service.

## Fastest demo (no credentials)

Requirements: Node.js 22.13+ and npm.

```powershell
npm install
npm run dev
```

Open `http://localhost:3000`. Demo mode is the default. The browser journey is deterministic and does not require PostgreSQL, OpenAI, LiveKit, or Google.

Recommended click path: Overview → Claim map → Economics lab → Survey intelligence → Deck studio → Investor arena → Forensic report → Privacy & controls.

## Full local stack

Docker is the simplest PostgreSQL/pgvector path:

```powershell
Copy-Item .env.example .env
docker compose up -d postgres
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r services\api\requirements-dev.txt
Push-Location services\api
..\..\.venv\Scripts\alembic.exe upgrade head
..\..\.venv\Scripts\python.exe scripts\seed_demo.py
..\..\.venv\Scripts\uvicorn.exe app.main:app --reload --port 8000
```

In another terminal:

```powershell
npm run dev
```

API documentation is at `http://localhost:8000/docs` outside production.

This build environment did not have Docker installed, so PostgreSQL was not started here. The migration was rendered offline and inspected; all API integration tests run against deterministic endpoints without a database dependency.

## Connected mode

Set `DEMO_MODE=false` and configure only the providers you need in `.env`:

For a deliberately public connected demo, also set `PUBLIC_CONNECTED_MODE=true`. This enables anonymized, rate-limited provider access for visitors and can incur OpenAI and LiveKit usage.

- OpenAI: `OPENAI_API_KEY`, `OPENAI_ANALYSIS_MODEL`, `OPENAI_EMBEDDING_MODEL`.
- LiveKit: `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `LIVEKIT_AGENT_NAME`, and optional STT/LLM/TTS model variables.
- Google: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`.
- Database: `DATABASE_URL`.

Secrets are server-only. No browser bundle reads provider keys.

OpenAI connected analysis uses the Responses API with Pydantic structured parsing and `store=False`. Invalid provider output is rejected; a connected failure returns a safe fallback state rather than synthetic evidence. The app follows current [OpenAI Structured Outputs documentation](https://developers.openai.com/api/docs/guides/structured-outputs).

## Validation

```powershell
npm run lint
npm test

Push-Location services\api
..\..\.venv\Scripts\ruff.exe check app tests migrations scripts
..\..\.venv\Scripts\python.exe -m pytest -q
..\..\.venv\Scripts\alembic.exe upgrade head --sql
```

The final local run completed with:

- Web lint: clean.
- Web production build: successful.
- Web rendered acceptance tests: passing.
- API tests: 15 passing.
- Python quality check: clean.
- SQLAlchemy mapper validation: successful.
- Alembic offline pgvector migration render: successful.

## Architecture at a glance

```mermaid
flowchart LR
    UI["Vinext / Next App Router UI"] --> DEMO["Deterministic demo engines"]
    UI --> API["FastAPI service"]
    API --> DB[("PostgreSQL + pgvector")]
    API --> OBJ["Object storage abstraction"]
    API --> OAI["OpenAI Responses API"]
    API --> GOOGLE["Google Forms / Sheets"]
    UI --> LK["LiveKit room"]
    LK --> VOICE["LiveKit Agents service"]
    VOICE --> API
```

The frontend lives at the repository root (`app/`) instead of `apps/web` because the selected Sites/vinext runtime requires its App Router, worker, and hosting manifest at the project root. It remains an isolated package surface; backend and voice workloads live under `services/`. This adaptation preserves Cloudflare Worker compatibility and the working deployment path.

## Documentation

- [Business requirements](docs/BRD.md)
- [High-level design](docs/HLD.md)
- [Architecture and flows](docs/ARCHITECTURE.md)
- [Data model and ERD](docs/DATA_MODEL.md)
- [Prompt engineering](docs/PROMPT_ENGINEERING.md)
- [Security and privacy](docs/SECURITY_PRIVACY.md)
- [Test plan](docs/TEST_PLAN.md)
- [Five-minute demo script](docs/DEMO_SCRIPT.md)
- [Prodapt judging matrix](docs/JUDGING_MATRIX.md)
- [LiveKit setup](docs/SETUP_LIVEKIT.md)
- [Google Forms setup](docs/SETUP_GOOGLE_FORMS.md)

## Genuine limitations

- Live microphone sessions require configured LiveKit/provider credentials; the same UI has a complete seeded replay and text fallback.
- Google import has a real OAuth/Forms connector boundary, but cannot complete consent until an OAuth client is supplied.
- PPTX is not claimed: reliable structured JSON and Markdown exports are implemented.
- Production object bytes are designed for R2; the browser demo only simulates document metadata after client-side validation.
- The generated social card was rejected because it introduced unsupported market inputs, so metadata intentionally remains text-only.
