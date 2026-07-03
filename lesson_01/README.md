# Lesson 01 — System Alert

It's 03:47 UTC. You are paged.

Meridian Corp's monitoring system has flagged anomalies. You will build three response configurations of increasing sophistication: a single monitoring agent, a four-agent sequential pipeline, and a three-agent parallel investigation team.

---

## Before you open the notebook

- [ ] Completed Lesson 00 (notebook ran end-to-end)
- [ ] `uv sync` run at the repo root (shared environment — no per-lesson install needed)
- [ ] Jupyter kernel registered (`uv run python -m ipykernel install --user --name agents-with-googleadk`)
- [ ] `.env` filled in at the repo root (`GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`, `GOOGLE_GENAI_USE_VERTEXAI=1`)
- [ ] Select the `agents-with-googleadk` kernel when you open the notebook

---

## What you'll build

- A single `MonitorAgent` with a tool that reads (mock) infrastructure metrics
- A four-agent `SequentialAgent` pipeline: triage → investigate → remediate → report
- A three-agent `ParallelAgent` team that investigates three systems simultaneously
- Timing instrumentation that makes the sequential vs. parallel performance difference visible

---

## ADK concepts introduced

- **Plain function tools** — regular Python functions passed to `tools=[...]`; ADK wraps them automatically
- **`SequentialAgent`** — chains agents so each agent's output feeds the next; deprecated in ADK 2.x but functional
- **`ParallelAgent`** — runs sub-agents concurrently; deprecated in ADK 2.x but functional
- **Wall-clock timing** — `time.time()` before and after `async for` to measure LLM pipeline latency
