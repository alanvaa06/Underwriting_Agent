---
title: Underwriter Agent
emoji: 🏠
colorFrom: red
colorTo: yellow
sdk: docker
app_port: 7860
pinned: false
---

<div align="center">

# 🏠 Underwriter Agent

**Multi-agent mortgage underwriting demo: six LangGraph agents review a synthetic applicant and stream their reasoning live to the browser.**

[![CI](https://github.com/alanvaa06/Underwriting_Agent/actions/workflows/test.yml/badge.svg)](https://github.com/alanvaa06/Underwriting_Agent/actions/workflows/test.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776ab?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
![LangGraph](https://img.shields.io/badge/LangGraph-0.2-1c3c3c?logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![Chroma](https://img.shields.io/badge/Chroma-0.5-orange)
![Docker](https://img.shields.io/badge/Docker-ready-2496ed?logo=docker&logoColor=white)
[![Open in HF Spaces](https://img.shields.io/badge/🤗%20Spaces-Try%20it%20live-blue)](https://huggingface.co/spaces/alanvaa/underwriter-agent)

[Try it live](#try-it-live) · [How it works](#how-it-works) · [Features](#key-features) · [Quickstart](#local-quickstart) · [API](#api) · [Development](#development) · [Tech stack](#tech-stack)

</div>

---

Six LangGraph agents (**Credit, Income, Asset, Collateral, Critic, Decision**) collaborate over a synthetic applicant profile and render **APPROVED / CONDITIONAL_APPROVAL / DENIED** with a risk score and decision memo. A live SSE stream lights up the workflow as each agent thinks.

## Try it live

→ **[huggingface.co/spaces/alanvaa/underwriter-agent](https://huggingface.co/spaces/alanvaa/underwriter-agent)**

> [!NOTE]
> Bring your own OpenAI key (used per-request, never stored). One full run ≈ $0.15.

## How it works

```mermaid
flowchart TD
  init([Initialize]) --> sup{Supervisor}
  sup --> credit[Credit] --> sup
  sup --> income[Income] --> sup
  sup --> asset[Asset] --> sup
  sup --> collateral[Collateral] --> sup
  sup --> critic[Critic] --> decision[Decision] --> done([Done])
```

A FastAPI backend (`app/`) hosts the SSE streaming endpoint. The pure-domain `underwriter/` package owns the LangGraph workflow, agents, RAG retrieval, and PII sanitization, with zero web-framework imports. The static vanilla-JS frontend (`frontend/`) consumes the SSE stream and animates a Mermaid diagram of the agent graph.

RAG context is built once from `data/underwriting_policies.pdf` into a Chroma store committed to `data/chroma/` and baked into the Docker image. No HF Pro tier required.

## Key features

| | |
|---|---|
| **Six specialist agents** | Credit, Income, Asset, Collateral, Critic and Decision, one agent per file under [`underwriter/agents/`](underwriter/agents/) |
| **Policy-grounded RAG** | Underwriting policies PDF indexed into a pre-built Chroma store |
| **PII sanitization** | Applicant data is sanitized before any LLM call |
| **Live streaming** | SSE events for agent progress, live per-agent token stream and cost |
| **Cost meter** | GPT-4o pricing constants and a per-agent cost breakdown table |
| **Decision memo export** | PDF export of the memo (jsPDF) |
| **UX polish** | Dark mode, English/Spanish toggle, mock-data button with bundled applicant cases |
| **Rate limiting** | In-memory per-IP limit on `/api/run`: 5 runs per minute |

## Local quickstart

```bash
git clone https://github.com/alanvaa06/Underwriting_Agent.git
cd Underwriting_Agent
python -m venv .venv && source .venv/bin/activate    # or .venv\Scripts\activate on Windows
pip install -r requirements-dev.txt
export OPENAI_API_KEY=sk-...                          # only for build_chroma + e2e tests
python scripts/build_chroma.py                        # one-time vector store build
uvicorn app.main:app --reload --port 7860
# open http://localhost:7860
```

Or with Docker (see [`docs/deployment.md`](docs/deployment.md)):

```bash
docker build -t underwriter-agent:dev .
docker run --rm -p 7860:7860 underwriter-agent:dev
# open http://localhost:7860
```

> [!IMPORTANT]
> `OPENAI_API_KEY` ([`.env.example`](.env.example)) is for local development only: `scripts/build_chroma.py` and `tests/test_e2e.py`. At runtime the app takes the OpenAI key from the user via the form; do not set it in production.

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/healthz` | Health check |
| `GET` | `/api/cases` | Bundled synthetic applicant cases |
| `POST` | `/api/run` | Run the underwriting workflow and stream events over SSE |

The SSE event protocol is documented in [`docs/architecture.md`](docs/architecture.md#sse-event-protocol).

## Architecture

```
├── app/           # FastAPI shell: routes, SSE, Pydantic schemas, rate limit (no business logic)
├── underwriter/   # pure domain: state, tools, agents, LangGraph workflow, RAG, pricing
├── frontend/      # static SPA (vanilla JS + Tailwind CDN + Mermaid), no build step
├── data/          # policies PDF, JSON test cases, pre-built Chroma store
├── scripts/       # build_chroma.py, run_local.sh
├── notebooks/     # original course lab notebook
└── tests/         # unit (mocked LLM) → integration (TestClient + SSE) → e2e (real LLM, gated)
```

See [`docs/architecture.md`](docs/architecture.md) and the design spec at [`docs/superpowers/specs/2026-05-26-underwriter-mvp-design.md`](docs/superpowers/specs/2026-05-26-underwriter-mvp-design.md). Release notes live in [`CHANGELOG.md`](CHANGELOG.md).

## Development

```bash
pip install -r requirements.txt -r requirements-dev.txt
ruff check .
mypy app/ underwriter/
pytest --cov=underwriter --cov=app --cov-fail-under=85
```

CI runs lint, type-check and the test suite ([`test.yml`](.github/workflows/test.yml)); real-LLM end-to-end tests run on demand via [`e2e.yml`](.github/workflows/e2e.yml) (manual dispatch). Unit and integration tests mock the LLM; only `tests/test_e2e.py` calls OpenAI, gated by `OPENAI_API_KEY`.

## Tech stack

LangGraph · LangChain · FastAPI · Pydantic v2 · Chroma · OpenAI (gpt-4o) · Mermaid · Tailwind CSS

## Origin

Built from a Johns Hopkins / GreatLearning Agentic AI course lab notebook ([`notebooks/Senior_Mortgage_Underwriting_Walkthrough.ipynb`](notebooks/Senior_Mortgage_Underwriting_Walkthrough.ipynb)) and productionized as a portfolio piece. Course content remains as a teaching artifact.

> [!WARNING]
> This is a demo on synthetic applicant data, not a lending decision system.

## License

MIT — see [`LICENSE`](LICENSE).

---

<div align="center">

Built by **Alan Vazquez, CFA** · [@alanvaa06](https://github.com/alanvaa06)

</div>
