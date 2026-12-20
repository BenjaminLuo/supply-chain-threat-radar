# Project Radar (Supply Chain Threat Radar)

A multi-agent supply chain disruption detection and decision-support console built around Boeing Commercial Airplanes' N-tier supplier network. It monitors public news signals, maps threats down through N-tier supplier dependencies, clusters duplicate alerts, and generates structured mitigation playbooks with human-in-the-loop governance.

Built for UofT `APS1013` (Applied Innovation), mentored by and presented to Deloitte.

![Project Radar Interface Demo](docs/demo.gif)

## Architecture & Process Diagrams

| End-to-End Process Flow | System Use Case Map |
| :---: | :---: |
| ![Process Flow](docs/uml-process-mvp.png) | ![Use Case Map](docs/uml-use-case-mvp.png) |

## What It Does

- **Multi-agent signal pipeline (`backend/agents/`):** Validates supply-base scope (`verify_supply_base.py`), pulls public news feeds (`collect_signals.py`), extracts structured disruption cards with an LLM (`analyze_signals.py`), and drafts mitigation playbooks (`generate_mitigation_and_validation.py`).
- **Signal clustering and deduplication:** Clusters overlapping alerts targeting the same facility using a >= 65% token Jaccard similarity threshold so duplicate articles merge into one threat card instead of flooding the dashboard.
- **Interactive 5-tab cockpit (`frontend/`):**
  - **Risk Radar:** KPI scorecard, Leaflet geospatial map of supply nodes and ports, and an active threat registry with a slide-out inspection drawer.
  - **Ingestion Pipeline:** GeoJSON upload and schema validation for supplier coordinates.
  - **Mitigation Playbook:** Scenario branches (A/B/C), cost-impact deltas, supplier outreach email drafts, FAA compliance checklist, and executive sign-off toggles.
  - **Action Orchestration:** Simulated supplier availability queries and SAP ERP procurement logs.
  - **Governance Console:** Model telemetry (TPR/FPR), dropped low-risk signals, tunable risk weights, and analyst feedback loops.

## Tech Stack

- **Frontend:** React, Vite, Leaflet, CSS design tokens (light and dark mode)
- **Backend & Agents:** Python, FastAPI, Uvicorn, OpenAI API, NewsAPI / Google News RSS
- **Data & Diagrams:** JSON / GeoJSON knowledge graphs, D2 (`architecture.svg`), Mermaid / PlantUML

## Getting Started

The frontend boots immediately against bundled static data under `frontend/src/data/` and `frontend/public/data/` with no API keys required.

### 1. Frontend

```bash
git clone https://github.com/BenjaminLuo/supply-chain-threat-radar.git
cd supply-chain-threat-radar/frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

### 2. Backend (Optional: Live News & Agent Pipeline)

Copy `.env.example` to `.env.local` (gitignored) and add your `OPENAI_API_KEY` and `NEWS_API_KEY`:

```bash
cp .env.example .env.local
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 127.0.0.1 --port 8000
```

## Project Structure

```text
.
├── frontend/        # React + Vite 5-tab dashboard and geospatial map
├── backend/         # FastAPI server and 4-stage Python AI agent pipeline
├── scripts/         # Knowledge graph generator, RSS batch processor, schema validator
├── docs/            # Demo GIF, UML diagrams, business case study, slide outline
├── archive/         # Historical supplier lists, scratch scripts, and archived scheduler
└── .env.example     # Environment variable template (copy to .env.local)
```
