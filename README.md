# Agents in the Field — Google ADK Course

> Build production-grade AI agents with Google ADK. One mission at a time.

A self-paced Python notebook course built on [Google Agent Development Kit (ADK)](https://google.github.io/adk-docs/). Each lesson drops you into an escalating operational scenario at a fictional enterprise called Meridian Corp. You build real, working agents — not toy examples — against live Gemini models on Vertex AI.

---

## What this is

Most agent tutorials show you a chatbot. This course shows you agent architecture. By the end you will have built:

- A single-turn agent with tool use
- A four-stage sequential pipeline (triage → investigate → remediate → report)
- A parallel multi-system investigator with timing instrumentation
- A stateful loop agent that iterates until a condition is met
- An agent-as-tool coordinator pattern
- A persistent memory system backed by SQLite and Vertex AI Search RAG

Every pattern is production-relevant. Everything runs on Google-native infrastructure with Application Default Credentials — no API keys, no mocked backends.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Python 3.11+ | Required by ADK |
| Google Cloud account | Free tier works for Lessons 00–02 |
| `gcloud` CLI | For ADC auth and API enablement |
| VS Code + Jupyter extension | Recommended; any Jupyter environment works |

See [SETUP.md](SETUP.md) for step-by-step install instructions including Windows equivalents.

---

## Lesson Map

| # | Mission | Agent Patterns | Difficulty |
|---|---|---|---|
| [00](lesson_00/) | **Clearance Request** — Run your first agent and verify your environment | `Agent`, `InMemoryRunner`, single-turn session | ⬛ Onboarding |
| [01](lesson_01/) | **System Alert** — Triage an infrastructure incident with increasing agent sophistication | `Agent` with tools, `SequentialAgent`, `ParallelAgent` | ⬛⬛ Intermediate |
| [02](lesson_02/) | **The Architecture Files** — Coordinate a multi-agent investigation with loops and delegation | `LoopAgent`, coordinator pattern, `AgentTool` | ⬛⬛⬛ Advanced |
| [03](lesson_03/) | **Total Recall** — Give your agents persistent memory and institutional knowledge retrieval | Persistent sessions (SQLite), `VertexAiSearchTool` RAG | ⬛⬛⬛⬛ Expert |

Each lesson has its own `README.md` with a prereqs checklist. Read it before opening the notebook.

---

## Quickstart

```bash
# 1. Clone
git clone https://github.com/YOUR_USERNAME/agents-with-googleadk
cd agents-with-googleadk

# 2. Install dependencies (single shared environment)
uv sync

# 3. Register the Jupyter kernel
uv run python -m ipykernel install --user --name agents-with-googleadk

# 4. Configure environment
cp .env.example .env
# Edit .env — set GOOGLE_CLOUD_PROJECT and verify GOOGLE_GENAI_USE_VERTEXAI=1

# 5. Authenticate
gcloud auth application-default login

# 6. Open Lesson 00
code lesson_00/notebook.ipynb
```

---

## Stack

| Layer | Technology |
|---|---|
| Agent framework | `google-adk==2.3.0` |
| Model | Gemini 2.5 Flash (`gemini-2.5-flash`) |
| Auth | Application Default Credentials (ADC) via `gcloud` |
| Runtime | Vertex AI |
| Package manager | `uv` — single `pyproject.toml` at repo root |
| Notebooks | Jupyter (VS Code recommended) |
| Persistent sessions | SQLite via `SqliteSessionService` (Lesson 03) |
| Knowledge retrieval | Vertex AI Search (Lesson 03) |

---

## Repository Structure

```
agents-with-googleadk/
├── .env.example          # Environment variable template
├── pyproject.toml        # Shared dependencies for all lessons
├── uv.lock               # Pinned dependency lockfile
├── SETUP.md              # Full environment setup guide
├── lesson_00/            # Clearance Request
│   ├── README.md
│   └── notebook.ipynb
├── lesson_01/            # System Alert
│   ├── README.md
│   └── notebook.ipynb
├── lesson_02/            # The Architecture Files
│   ├── README.md
│   └── notebook.ipynb
└── lesson_03/            # Total Recall
    ├── README.md
    ├── notebook.ipynb
    └── assets/           # Document corpus for Vertex AI Search
        ├── incident-runbook-INC-0041.txt
        ├── meridian-infra-overview.txt
        └── ai-ops-policy.txt
```

---

## The Scenario

You have been hired as an AI Ops Engineer at **Meridian Corp**, an enterprise running a fleet of AI agents across critical infrastructure. The division is understaffed. The systems are fragile. Each lesson is a mission briefing.

The problems escalate. By Lesson 03, you are architecting memory systems for an agent that must remember context across restarts and retrieve institutional knowledge from a corpus of internal documents — while on the clock.

---

## License

MIT
