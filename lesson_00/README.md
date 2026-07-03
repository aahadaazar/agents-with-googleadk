# Lesson 00 — Clearance Request

This lesson sets up your ADK environment and runs your first agent. You will define a Meridian Corp security agent named ARIA, initialize a runner, and execute a single-turn handshake. By the end, you will have a working ADK agent running locally against Gemini 2.5 Flash.

---

## Before you open the notebook

- [ ] Completed `SETUP.md` (see [root SETUP.md](../SETUP.md))
- [ ] GCP project created and set as default (`gcloud config set project YOUR_PROJECT_ID`)
- [ ] Vertex AI API enabled in GCP Console
- [ ] ADC configured (`gcloud auth application-default login`)
- [ ] uv installed and `uv sync` run at the repo root
- [ ] Jupyter kernel registered (`uv run python -m ipykernel install --user --name agents-with-googleadk`)
- [ ] `.env` filled in at repo root (`GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`, `GOOGLE_GENAI_USE_VERTEXAI=1`)
- [ ] Select the `agents-with-googleadk` kernel when you open the notebook

---

## What you'll build

- A Gemini-powered ADK agent with a name, description, and instruction
- A single-turn session that sends a message and prints the agent's response
- A scaffold for your own personal ops agent

---

## ADK concepts introduced

- `Agent` — the core ADK primitive wrapping a Gemini model with an instruction
- `InMemoryRunner` — runs agents in-process, no server required
- `runner.run_async()` — async generator that yields events from the agent
