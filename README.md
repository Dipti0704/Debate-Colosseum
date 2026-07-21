# Debate Colosseum

**Disagreement is the product.**

Debate Colosseum is a multi-agent AI platform for pressure-testing complex business decisions. Instead of asking a single LLM for one confident-sounding answer, it puts a panel of specialist agents into a structured argument — surfaces where they genuinely disagree, gives them a chance to revise or defend their position, arbitrates conflicts that persist, and compiles everything into a decision memo that preserves dissent instead of averaging it away. A human reviews the memo before anything leaves the system.

Founders, operators, and analysts get a transparent record of *how* a recommendation was reached and *where* the experts didn't agree — not just a final answer.

**Live app:** [debate-colosseum.app](https://debate-colosseum.app/)

---

## Table of Contents

- [Why](#why)
- [How It Works](#how-it-works)
- [Architecture Diagram](#architecture-diagram)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Testing](#testing)
- [Deployment](#deployment)
- [Known Limitations](#known-limitations)

---

## Why

Business decisions are often made from a single LLM prompt that returns one confident-sounding perspective — hiding uncertainty and suppressing minority viewpoints. Debate Colosseum forces independent analysis, structured disagreement, and transparent conflict resolution before a human ever sees a recommendation.

It's built for:
- **Founders/operators** making high-stakes calls — pricing, hiring, market expansion, pivots.
- **Investment analysts** stress-testing a thesis before committing capital.
- **Strategy teams** that need a structured, auditable deliberation record rather than a single opaque answer.

## How It Works

1. **Ingest** — A user submits a problem statement plus optional supporting documents (PDF/TXT/MD). Documents are chunked, embedded, and indexed into an ephemeral, in-memory vector store scoped to that run.
2. **Turn 1 — Independent Analysis** — Three domain experts (**Growth**, **Finance**, **Risk**) analyze the problem in parallel, each grounded with retrieval-augmented context, live web search, and (for Finance) a deterministic financial calculator.
3. **Moderation** — A deterministic scorer measures disagreement across recommendation labels, confidence spread, and risk-severity divergence, and an LLM summarizes the actual points of conflict.
4. **Turn 2 — Peer-Aware Revision** — If disagreement clears a threshold, each expert sees their peers' Turn 1 positions and the moderator's conflict report, then revises or explicitly defends their stance with `dissent_notes`.
5. **Arbitration** — If disagreement still persists after Turn 2, an impartial arbiter rules narrowly on the flagged conflicts only — it doesn't re-run the debate.
6. **Synthesis** — A synthesizer compiles a structured `DecisionMemo`: executive summary, recommendation, confidence, expert positions, agreements/disagreements, a risk register, and next steps — with unresolved dissent explicitly preserved rather than flattened.
7. **Guardrails** — The memo passes a deterministic structural check (non-empty risk register/next steps, minimum summary length, valid recommendation enum) and an LLM-based ethics/policy check, failing closed on error.
8. **Human-in-the-Loop Review** — The graph pauses for human review. The user can send a free-text refinement query, which a gatekeeper node routes to either a lightweight synthesizer-only edit or a full targeted re-debate with the relevant experts — producing a new memo version.

## Architecture Diagram

```mermaid
graph TD

%% Styling and Palettes
classDef startEnd fill:#1b5e20,color:#ffffff,stroke:#0d3010,stroke-width:2px;
classDef terminal fill:#b71c1c,color:#ffffff,stroke:#6e0e0e,stroke-width:2px;
classDef decision fill:#fff3cd,color:#5c4400,stroke:#caa400,stroke-width:2px;
classDef agent fill:#e3edff,color:#0b2a6b,stroke:#5b86d6,stroke-width:1.5px;
classDef moderator fill:#ffe3e3,color:#7a1212,stroke:#d65b5b,stroke-width:1.5px;
classDef synth fill:#e8e0ff,color:#3a1a7a,stroke:#8a6bd6,stroke-width:1.5px;
classDef guard fill:#fff0db,color:#7a4a00,stroke:#d68b1a,stroke-width:1.5px;
classDef human fill:#d6f5e3,color:#0d4d2c,stroke:#2fa86b,stroke-width:2px;
classDef process fill:#f5f5f5,color:#222222,stroke:#888888,stroke-width:1.5px;
classDef inputOutput fill:#f8f9fa,color:#222222,stroke:#6c757d,stroke-width:1.5px;
classDef hitl fill:#d6f5e3,color:#0d4d2c,stroke:#2fa86b,stroke-width:2px;

%% Elements
Start([Start Run]):::startEnd

%% Input Stage
subgraph InputStage ["1. Input & RAG Ingestion"]
    Input["Problem Statement & Docs (PDF/TXT/MD)"]:::inputOutput
    IngestNode["ingest_context (Node)"]:::process
    ChromaStore[("Ephemeral Chroma DB")]:::inputOutput
    Reranker["Cross-Encoder Reranker<br/>(ms-marco-MiniLM-L-6-v2)"]:::process
end

%% Turn 1 Expert Analysis
subgraph Turn1 ["2. Turn 1: Independent Analysis"]
    GrowthT1["expert_growth (Node)<br/>Growth Agent"]:::agent
    FinanceT1["expert_finance (Node)<br/>Finance Agent"]:::agent
    RiskT1["expert_risk (Node)<br/>Risk Agent"]:::agent

    FinCalc["financial_calculator (Tool)<br/>(NPV, ROI, IRR, Breakeven)"]:::process
    TavilySearch["web_search (Tool)<br/>(Tavily API)"]:::process
    DocRetrieval["doc_retrieval (Tool)"]:::process
end

%% Moderation Stage 1
subgraph Moderation1 ["3. Turn 1 Moderation"]
    ModeratorT1["moderator_t1 (Node)<br/>Deterministic scoring (0.0 - 1.0)"]:::moderator
    CheckT1{"Score >= 0.2?"}:::decision
end

%% Turn 2 Peer-Aware Revision
subgraph Turn2 ["4. Turn 2: Peer-Aware Revision"]
    GrowthT2["expert_growth_r2 (Node)<br/>Growth Agent (Turn 2)"]:::agent
    FinanceT2["expert_finance_r2 (Node)<br/>Finance Agent (Turn 2)"]:::agent
    RiskT2["expert_risk_r2 (Node)<br/>Risk Agent (Turn 2)"]:::agent
end

%% Moderation Stage 2
subgraph Moderation2 ["5. Turn 2 Moderation"]
    ModeratorT2["moderator_t2 (Node)<br/>Deterministic re-scoring"]:::moderator
    CheckT2{"Score >= 0.7?"}:::decision
end

%% Turn 3 Arbiter
subgraph Turn3 ["6. Turn 3: Focused Arbitration"]
    ArbiterNode["arbiter (Node)<br/>Rules on specific conflicts"]:::agent
end

%% Synthesis & Guardrails
subgraph SynthesisStage ["7. Synthesis & Quality Gate"]
    SynthesizerNode["synthesizer (Node)<br/>DecisionMemo Compiler"]:::synth
    GuardrailNode["guardrail_check (Node)<br/>Rule-based + LLM Ethical Safety"]:::guard
end

%% Human in the Loop
subgraph HITL ["8. Human-in-the-Loop Review"]
    HumanReviewNode["human_review (Node)<br/>(LangGraph Interrupt Point)"]:::human
    FastAPI["FastAPI Backend<br/>POST /review"]:::process
    Streamlit["Streamlit UI<br/>Approve / Feedback / Abandon"]:::inputOutput
    CheckDecision{"Human Decision?"}:::decision
end

%% Feedback Loop
subgraph FeedbackLoop ["9. Feedback Loop Processing"]
    SlackWebhook["Slack Webhook Action<br/>(Sends Memo on Approval)"]:::inputOutput
    GatekeeperNode["moderator_gatekeeper (Node)<br/>Check feedback scope"]:::moderator
    CheckTarget{"Target?"}:::decision

    GrowthFB["expert_growth_fb (Node)"]:::agent
    FinanceFB["expert_finance_fb (Node)"]:::agent
    RiskFB["expert_risk_fb (Node)"]:::agent
end

%% Connections
Start --> Input
Input --> IngestNode
IngestNode --> ChromaStore

%% RAG Retrieval
ChromaStore --> DocRetrieval
DocRetrieval --> Reranker

Reranker --> GrowthT1
Reranker --> FinanceT1
Reranker --> RiskT1

%% Turn 1 Tooling
GrowthT1 -.-> TavilySearch
GrowthT1 -.-> DocRetrieval

FinanceT1 -.-> FinCalc
FinanceT1 -.-> DocRetrieval

RiskT1 -.-> TavilySearch
RiskT1 -.-> DocRetrieval

%% To Moderator 1
GrowthT1 --> ModeratorT1
FinanceT1 --> ModeratorT1
RiskT1 --> ModeratorT1

ModeratorT1 --> CheckT1

%% Moderator 1 Routes
CheckT1 -- "No (Score < 0.2)" --> SynthesizerNode

CheckT1 -- "Yes (Score >= 0.2)" --> GrowthT2
CheckT1 -- "Yes (Score >= 0.2)" --> FinanceT2
CheckT1 -- "Yes (Score >= 0.2)" --> RiskT2

%% Turn 2 Peer Context Injection
GrowthT2 --> ModeratorT2
FinanceT2 --> ModeratorT2
RiskT2 --> ModeratorT2

ModeratorT2 --> CheckT2

%% Moderator 2 Routes
CheckT2 -- "No (Score < 0.7)" --> SynthesizerNode
CheckT2 -- "Yes (Score >= 0.7)" --> ArbiterNode

ArbiterNode --> SynthesizerNode

%% Post Synthesis
SynthesizerNode --> GuardrailNode
GuardrailNode --> HumanReviewNode

%% Human Interaction
HumanReviewNode <--> FastAPI
FastAPI <--> Streamlit

HumanReviewNode --> CheckDecision

%% Human Decision Routes
CheckDecision -- "approved" --> SlackWebhook
CheckDecision -- "abandoned" --> End([End Run]):::terminal

SlackWebhook --> End

CheckDecision -- "feedback" --> GatekeeperNode

%% Feedback Routes
GatekeeperNode --> CheckTarget

CheckTarget -- "synthesizer_only" --> SynthesizerNode
CheckTarget -- "growth" --> GrowthFB
CheckTarget -- "finance" --> FinanceFB
CheckTarget -- "risk" --> RiskFB

GrowthFB --> SynthesizerNode
FinanceFB --> SynthesizerNode
RiskFB --> SynthesizerNode
```

> **Note:** This diagram reflects the original design (Streamlit UI, explicit Approve/Feedback/Abandon controls). The shipped product uses a **Next.js** frontend instead of Streamlit, and the human-review step is a memo-refinement workspace: the Approve/Abandon buttons are hidden in the current UI in favor of free-text refinement queries, though the underlying FastAPI endpoint (`/runs/{id}/review`) still accepts `approved` / `feedback` / `abandoned` decisions and still fires the Slack webhook on approval. The graph topology itself — ingestion, Turn 1/2 experts, moderation, arbitration, synthesis, guardrails, HITL, and the feedback loop — is otherwise unchanged in the current codebase.

## Tech Stack

**Backend**
- **Orchestration:** [LangGraph](https://github.com/langchain-ai/langgraph) (`StateGraph`, conditional edges, `interrupt_before`, checkpointing) + LangChain
- **LLM providers:** Multi-provider via `init_chat_model` — Anthropic (Claude, default), OpenAI, Google Vertex AI / Gemini — switchable via `LLM_PROVIDER` / `LLM_MODEL`
- **API:** FastAPI + Uvicorn (async)
- **Schemas:** Pydantic v2 + `pydantic-settings`
- **RAG:** ChromaDB (ephemeral, per-run, in-memory), `sentence-transformers` (local embeddings + cross-encoder reranking), LangChain `RecursiveCharacterTextSplitter`, PyPDF2 for PDF extraction
- **Web search:** Tavily API
- **Auth:** Google OAuth2 + JWT (`python-jose`)
- **Persistence:** Supabase (Postgres) for users, runs, and sessions, with an in-memory fallback
- **Rate limiting:** Custom sliding-window Starlette middleware
- **Observability:** LangSmith tracing
- **Testing:** pytest

**Frontend**
- **Next.js 14** (App Router) + React 18 + TypeScript
- **Tailwind CSS** for styling, `geist` + Source Serif 4 for typography
- **lucide-react** for icons

**Deployment**
- AWS EC2 via GitHub Actions (deploys on push to `production`)
- systemd units for backend (Uvicorn) and frontend (`npm start`)
- Nginx reverse proxy with long-lived timeouts to accommodate LLM latency

## Features

- **Problem input** with drag-and-drop / click-to-attach multi-file upload (PDF, TXT, MD)
- **Google OAuth sign-in** with JWT-based sessions
- **Live debate timeline** — a progressive feed showing each phase (ingestion → Turn 1 → moderation → Turn 2 → synthesis → guardrails) as it completes
- **Session/run history** with live status indicators (running / awaiting review / completed)
- **Multi-agent debate engine** — Growth, Finance, and Risk experts with independent Turn 1 analysis and peer-aware Turn 2 revision
- **Deterministic + LLM moderation** — a weighted disagreement score (recommendation distance, confidence spread, risk-severity divergence) plus a human-readable conflict summary
- **Narrow-scope arbitration** — rules only on flagged disagreements, never re-runs the full debate
- **Structured decision memos** with recommendation, confidence, expert positions, risk register, next steps, and full version history
- **Refinement loop** — free-text follow-up queries routed by a gatekeeper to either a quick synthesizer edit or a full targeted re-debate
- **Dual-stage guardrails** — deterministic structural validation plus an LLM ethics/policy check, fail-closed on error
- **Rate limiting** — per-user/session/IP sliding-window limits on run creation and reviews
- **RAG-grounded agents** — document retrieval (with cross-encoder reranking), live web search, and a deterministic financial calculator (ROI/NPV/IRR/breakeven) so agents aren't doing LLM arithmetic
- **Human-in-the-loop** — resumable LangGraph checkpointing pauses the graph for review
- **Light/dark theme toggle**
- **Slack integration** — posts the finalized memo to a configured webhook on approval

## Project Structure

```
.
├── src/
│   ├── agents/          # Growth, Finance, Risk experts, arbiter, synthesizer, moderator
│   ├── api/              # FastAPI app, endpoints, background run execution
│   ├── auth/             # Google OAuth, JWT, session management
│   ├── db/               # Supabase client, user/run stores
│   ├── guardrails/        # Deterministic + LLM safety checks
│   ├── hitl/              # Human-in-the-loop review handling
│   ├── middleware/        # Rate limiting
│   ├── rag/               # Document ingestion, chunking, vector store
│   ├── tools/             # doc_retrieval, web_search, financial_calc
│   ├── graph.py           # LangGraph workflow assembly
│   ├── schemas.py         # Pydantic models (GraphState, DecisionMemo, etc.)
│   └── config.py          # Settings and environment configuration
├── frontend-next/         # Next.js 14 App Router frontend
│   ├── app/                # Pages (landing, app, auth callback, run view)
│   ├── components/          # DebateFeed, MemoCard, Sidebar, AuthGuard, etc.
│   └── lib/                  # API client, auth, session, storage helpers
├── tests/                 # pytest suite (agents, moderator, guardrails, RAG, tools, etc.)
│   └── eval/               # Scenario-based evaluation harness
├── synthetic_docs/         # Sample documents for exercising the RAG pipeline
├── deploy/                # systemd unit files, nginx config
└── .github/workflows/      # CI/CD (deploy on push to production)
```

## Getting Started

### Prerequisites
- Python 3.11+
- Node.js 18+
- API keys for at least one LLM provider (Anthropic, OpenAI, or Google), plus optionally Tavily, Google OAuth, and Supabase credentials

### Backend

```bash
git clone <this-repo>
cd debate_colosseum-development

python -m venv .venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows

pip install -r requirements.txt
cp .env.example .env        # then fill in your API keys / credentials

pytest tests/               # optional: run the test suite

uvicorn src.api.main:app --reload   # backend on http://localhost:8000
```

### Frontend

```bash
cd frontend-next
cp .env.example .env        # sets NEXT_PUBLIC_API_BASE
npm install
npm run dev                 # frontend on http://localhost:3000
```

### Evaluation Harness

```bash
python tests/eval/run_eval.py --scenario all   # or a scenario number 1-5
```

Runs five hardcoded end-to-end scenarios (EU expansion, discount campaign, competitor acquisition, hiring with RAG documents, and a prompt-injection check) directly against the graph and logs results to `logs/eval_results/`.

## Environment Variables

**Backend (`.env`)**

| Variable | Purpose |
|---|---|
| `LLM_PROVIDER` / `LLM_MODEL` | Selects the active LLM (`anthropic`, `openai`, `google_vertex_ai`, `google_genai`) |
| `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` / `GEMINI_API_KEY` / `GOOGLE_CLOUD_PROJECT` | Provider credentials |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth app credentials |
| `JWT_SECRET_KEY` / `JWT_ALGORITHM` / `JWT_EXPIRY_HOURS` | JWT session signing |
| `FRONTEND_URL` / `BACKEND_URL` | Used for OAuth redirects |
| `LANGSMITH_TRACING` / `LANGSMITH_ENDPOINT` / `LANGSMITH_API_KEY` / `LANGSMITH_PROJECT` | LangSmith observability |
| `SUPABASE_URL` / `SUPABASE_ANON_KEY` / `SUPABASE_SERVICE_ROLE_KEY` | Persistence layer |
| `TAVILY_API_KEY` | Web search tool |
| `SLACK_WEBHOOK_URL` | Optional Slack notification on memo approval |
| `RATE_LIMIT_RUNS_PER_HOUR` / `RATE_LIMIT_REQUESTS_PER_MINUTE` | Rate limiting thresholds |
| `SESSION_TTL_HOURS` / `SESSION_REFRESH_INTERVAL_MINUTES` / `SESSION_CLEANUP_INTERVAL_MINUTES` | Session lifecycle |

See `.env.example` for the full template.

**Frontend (`frontend-next/.env`)**

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_BASE` | Base URL of the backend API (e.g. `http://localhost:8000`) |

## Testing

The `tests/` suite covers the full pipeline:

| Area | File |
|---|---|
| Turn 1 agent outputs | `tests/test_agents_t1.py` |
| Turn 2 peer-aware revision | `tests/test_agents_t2.py` |
| Agents wired to real tools (end-to-end) | `tests/test_agents_e2e.py` |
| Disagreement scoring & routing thresholds | `tests/test_moderator.py` |
| Decision memo synthesis & dissent preservation | `tests/test_synthesizer.py` |
| Guardrail pass/block/incomplete cases | `tests/test_guardrails.py` |
| RAG chunking, indexing, retrieval, reranking | `tests/test_rag.py` |
| Ingestion node behavior | `tests/test_ingest_node.py` |
| Tool integrations (web search, financial calc, doc retrieval) | `tests/test_tools.py` |
| Rate limiting middleware | `tests/test_rate_limiter.py` |
| Session lifecycle | `tests/test_session_manager.py` |

Run everything with:

```bash
pytest tests/
```

## Deployment

The project deploys to AWS EC2 via GitHub Actions (`.github/workflows/deploy.yml`), triggered on push to the `production` branch:

1. SSH into the EC2 instance
2. Pull latest changes
3. Rebuild the Python virtual environment and run `npm ci && npm run build` for the frontend
4. Install/refresh the systemd units in `deploy/` (`debate-backend.service`, `debate-frontend.service`)
5. Reload Nginx (`deploy/nginx.conf` — routes `/api/`, `/docs`, `/openapi.json` to the backend on :8000, everything else to the frontend on :3000, with extended timeouts for long-running LLM calls)
6. Health-checks `/` and `/docs`

## Known Limitations

- LangGraph checkpointing currently uses `MemorySaver` (in-memory), not a persistent store — run state does not survive a backend restart.
- The original design's Streamlit frontend has been fully replaced by the Next.js app; some planning docs in this repo still describe the Streamlit-era flow.
- The Approve/Abandon human-review controls described in the architecture diagram above are not exposed in the current frontend, though the backend still supports them.
