# Managed Agent SRE - Incident-2277

An SRE-focused AI project that demonstrates how a managed cloud agent can investigate production incidents end to end by combining logs, metrics, deploy history, and code diffs.

![Managed Agent SRE Dashboard](./app-images/image.png)

## Professional Snapshot

This repository reflects my profile as an engineer working at the intersection of:

- Site Reliability Engineering (incident response and root-cause analysis)
- AI agents and tool orchestration
- Practical observability workflows

The project simulates a real incident and shows how an AI-powered SRE assistant can reduce mean time to diagnosis from manual triage to guided, evidence-based analysis.

## Project Overview

`Managed Agent SRE` is a Streamlit application centered around a fictional outage (`INCIDENT-2277`) in a checkout service.

The UI includes:

- Incident status and key reliability indicators (p99 latency, error rate, DB saturation)
- Signals timeline for event correlation
- Service-level context (checkout, cart, inventory)
- An interactive SRE agent panel for natural-language investigation

The agent can:

- Analyze a large application log in its cloud sandbox
- Request local telemetry and deploy context through custom tools
- Correlate timestamps across multiple data sources
- Identify the likely root cause and implicated commit

## Tech Stack

- Python 3.10+
- Streamlit
- Anthropic Managed Agents API
- JSON-based fixture data for logs, metrics, deploys, and diffs

## Architecture Highlights

- **Managed agent lifecycle:** agent, environment, session, and event streaming
- **Hybrid execution model:** cloud-side reasoning + local custom tool handlers
- **Stateful incident chat:** persistent sessions with retrievable event history
- **Separation of concerns:** UI and prompt scaffolding in `provided.py`, core agent wiring in `agent.py`

## Getting Started

### 1) Prerequisites

- Python `3.10+`
- Anthropic API key

### 2) Install and run

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env               # add ANTHROPIC_API_KEY
streamlit run app.py
```

Open `http://localhost:8501`.

## Incident Scenario

The dataset models a checkout degradation where latency and failures spike after a deploy. The investigation evidence is distributed across:

- `data/app.log`
- `data/metrics.json`
- `data/deploys.json`
- `data/diff.txt`

The SRE agent correlates these artifacts to explain what changed, when it changed, and why the service regressed.

## Repository Structure

```text
agent.py            # Agent lifecycle and tool-call handling
agent_complete.py   # Complete reference implementation
provided.py         # System prompt, tool schemas, and chat UI plumbing
app.py              # Incident dashboard entry point
pages/              # Metrics, Logs, Deploys pages
data/               # Incident fixtures (logs, metrics, deploys, diff)
ui.py, assets/      # Styling and visual components
e2e.py              # End-to-end flow test
```

## Why This Project Matters

This project demonstrates a practical path from traditional observability workflows to AI-assisted operations, with a focus on reliability, traceability, and faster incident resolution.

## License

MIT
