# SupplyShield

> **Real-Time Geopolitical Supply Chain Risk Intelligence**
> Multi-agent supplier screening with reproducible risk scores, cited news assessments, and reviewed mitigation plans.

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.135-green?logo=fastapi)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react)](https://react.dev)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)](https://docs.docker.com/compose/)
[![LLM](https://img.shields.io/badge/LLM-Groq%20Llama%203.3%2070B-orange)](https://groq.com)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

---

## The Problem

85% of Fortune 500 companies have zero real-time visibility into Tier-2 and Tier-3 supplier risk. They rely on quarterly audits and manual news monitoring — tools built for a pre-globalization world.

| Failure Mode | Real Cost |
|---|---|
| Stale compliance data | One missed OFAC update → $1–3M fine |
| No structured risk math | Single LLMs hallucinate sanctions status and tariff rates |
| No procurement gate | Auto-suspending a sole-source supplier can halt $1B+ in production within 24 hours |

SupplyShield turns supply chain risk from a quarterly, reactive process into **real-time, autonomous, and auditable intelligence**.

---

## Architecture

The React frontend sends screening requests through the FastAPI backend-for-frontend. The orchestrator starts RiskCalc, news analysis, and compliance screening concurrently. The Procurement Gate applies policy to their results. The Summarizer can turn those results into an executive brief.

```mermaid
flowchart TD
    O[Orchestrator] --> R[RiskCalc]
    O --> N[News Analysis Agent]
    O --> C[Compliance screening]
    R --> G[Procurement Gate]
    N --> G
    C --> G
    G --> M[Mitigation Planner]
    G --> A[Alternative Supplier Agent]
    M --> V[Recommendation Reviewer]
    A --> V
```

The News Analysis Agent runs in GeoIntel. The two recommendation specialists and reviewer run in Recommender. The BFF and orchestrator share the SQLite database through a named Docker volume.

---

## Key Features

### Real-Time OFAC Compliance
- Fuzzy-matches every supplier against the **OFAC Specially Designated Nationals (SDN) list** using RapidFuzz `token_set_ratio` (≥85% similarity threshold)
- SDN list **auto-downloads from the US Treasury** on startup and refreshes every 7 days; force-refresh via `POST /refresh-sdn`
- Implements the **OFAC 50% Rule**: uses live web search + Groq LLM to extract corporate ownership structure — if OFAC-linked parties cumulatively own ≥50%, the supplier is automatically `BLOCKED`
- The Procurement Gate gives sanctions blocks precedence over the structured risk score and news assessment.

### Deterministic Supplier Risk

RiskCalc selects a weight set from the available structured supplier data.

| Model | Factors | Triggered when |
|---|---|---|
| **Standard** (3 factors) | Geography, single-source exposure, lead time | Basic supplier record |
| **Onboarded** (up to 6) | Adds financial health, on-time delivery, and contract expiry | At least one extended field is available |
| **Expanded** (up to 12) | Adds fill rate, lead-time variability, audit pass rate, improvement index, cyber posture, and disruption frequency | At least one expanded field is available |

RiskCalc returns the components and normalized weights used in the score.

### News-Based Risk

The News Analysis Agent reviews supplied article excerpts or articles returned by NewsAPI. It checks that the coverage concerns the supplier, groups reports of the same event, and returns severity and evidence confidence with citations. Missing usable coverage is reported as `UNKNOWN`.

### Recommendation Agents

| Agent | Responsibility |
|---|---|
| **Mitigation Planner** | Proposes actions to protect existing orders using supplier metrics, buyer exposure, and reported disruptions. |
| **Alternative Supplier Agent** | Searches for backup suppliers and records evidence and qualification gaps against the category or part, certifications, and target lead time. |
| **Recommendation Reviewer** | Checks proposals against the evidence and procurement decision, then returns prioritized actions and candidates with outstanding checks. |

The specialists run in parallel. Buyers approve and carry out the actions.

### Procurement Gate

| Decision | Condition |
|---|---|
| `BLOCKED` | OFAC match or OFAC 50% Rule triggered |
| `REQUIRES_APPROVAL` | Deterministic score ≥ **0.65** or a severe supplier event with corroborating news evidence |
| `AUTO_APPROVED` | Other screenings after the compliance and manual-review checks |

### Additional Capabilities
- **Portfolio Dashboard** — aggregate KPIs, gate breakdown, country risk, category risk across all screened suppliers
- **Batch Screening** — screen every supplier in the database in one operation
- **Score Trend Detection** — `DETERIORATING` / `STABLE` / `IMPROVING` across successive screenings (delta threshold: ±0.05)
- **Excel Bulk Upload** — smart column detection across 22-field schema; no reformatting required
- **Supplier Self-Service Portal** — suppliers receive risk notifications, upload compliance documents, and track remediation actions
- **PDF Export** — branded risk report: components, OFAC matches, news, AI summary, gate decision
- **Full Audit Log** — every screening timestamped with score, decision, and components

---

## Project Structure

```
supplyshield_final/
├── config.py                   # Central config — all thresholds, weights, maps
├── docker-compose.yml          # Compose service definitions
├── requirements.txt            # Root Python dependencies
├── .env.example                # Environment variable template
│
├── bff/                        # Backend-for-Frontend (Port 8006)
│   ├── main.py                 # Auth, CRUD, PDF, Excel, orchestrator proxy
│   ├── Dockerfile
│   └── requirements.txt
│
├── orchestrator/               # Agent coordinator (Port 8000)
│   ├── main.py                 # Pipeline orchestration, DB, trend detection
│   └── Dockerfile
│
├── services/
│   ├── geointel/               # GeoIntel Agent (Port 8001)
│   │   ├── main.py             # OFAC screening, news, 50% rule
│   │   └── Dockerfile
│   ├── riskcalc/               # Risk Calculator (Port 8002)
│   │   ├── main.py             # Adaptive deterministic supplier scoring
│   │   └── Dockerfile
│   ├── gate/                   # Procurement Gate (Port 8003)
│   │   ├── main.py             # Decision logic
│   │   └── Dockerfile
│   ├── summarizer/             # Summarizer Agent (Port 8004)
│   │   ├── main.py             # Groq executive brief + rule-based fallback
│   │   └── Dockerfile
│   └── recommender/            # Recommender Agent (Port 8005)
│       ├── main.py             # Web search + Groq recommendations
│       └── Dockerfile
│
├── frontend/                   # React 18 + Vite + Tailwind
│   ├── src/
│   │   ├── pages/              # Login, Dashboard, Analysis, Portfolio, etc.
│   │   ├── components/         # Layout, ProtectedRoute, SupplierWorldMap, UI kit
│   │   ├── stores/             # Zustand: authStore, appStore, themeStore
│   │   └── api/                # bff.js — all BFF endpoint clients
│   └── Dockerfile              # nginx multi-stage build
│
├── data/
│   ├── suppliers.db            # SQLite database (auto-created)
│   ├── sdn.csv                 # OFAC SDN list (auto-downloaded)
│   └── suppliers.py            # DB schema and seed data
│
└── utils/
    ├── pdf_export.py           # ReportLab PDF generation
    └── auth.py                 # Auth helpers
```

---

## Quick Start

### Option 1 — Docker (Recommended)

**Prerequisites:** Docker Desktop, Git

```bash
git clone https://github.com/<your-username>/supplyshield.git
cd supplyshield

# Copy and fill in your API keys
cp .env.example .env
# Edit .env with your keys (see Environment Variables section)

# Build and start the services
docker compose up --build
```

Open [http://localhost](http://localhost) in your browser.

**Login credentials (demo):**
- Username: `admin`
- Password: `supplyshield2025`
- MFA: scan the QR code shown on the OTP setup screen with Google Authenticator or Authy

> The OFAC SDN list downloads automatically on first startup (~25 MB). This takes 30–60 seconds depending on your connection. Check `docker compose logs geointel` to confirm: `"Loaded 18,708 SDN records"`.

---

### Option 2 — Local Development

**Prerequisites:** Python 3.11+, Node.js 18+

#### 1. Install Python dependencies

```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install -r bff/requirements.txt
```

#### 2. Install and start the frontend

```bash
cd frontend
npm install
npm run dev                       # starts on http://localhost:5173
```

#### 3. Start each service in a separate terminal

```bash
# Terminal 1 — GeoIntel
cd services/geointel && uvicorn main:app --port 8001 --reload

# Terminal 2 — RiskCalc
cd services/riskcalc && uvicorn main:app --port 8002 --reload

# Terminal 3 — Gate
cd services/gate && uvicorn main:app --port 8003 --reload

# Terminal 4 — Summarizer
cd services/summarizer && uvicorn main:app --port 8004 --reload

# Terminal 5 — Recommender
cd services/recommender && uvicorn main:app --port 8005 --reload

# Terminal 6 — Orchestrator
cd orchestrator && uvicorn main:app --port 8000 --reload

# Terminal 7 — BFF
cd bff && uvicorn main:app --port 8006 --reload
```

#### 4. Seed the database (optional)

```bash
python data/suppliers.py          # creates schema + seeds 87 demo suppliers
python seed_demo_data.py          # adds demo company profile
```

---

## Environment Variables

Copy `.env.example` to `.env` and fill in the values:

```env
# ── LLM & Intelligence APIs ──────────────────────────────────
GROQ_API_KEY=           # Required for AI summaries and recommendations
                        # Free tier: https://console.groq.com
NEWSAPI_KEY=            # Required for live news risk detection
                        # Free tier: https://newsapi.org
SERPER_API_KEY=         # Required for web search (50% rule + recommender)
                        # Free tier: https://serper.dev

# ── Authentication ────────────────────────────────────────────
JWT_SECRET=change-this-to-a-long-random-string-in-production
JWT_EXPIRE_S=86400      # Token lifetime in seconds (default: 24 hours)
AUTH_REQUIRED=true      # Set to false to disable auth entirely (dev only)

# ── Database ──────────────────────────────────────────────────
DB_PATH=/app/data/suppliers.db   # Set automatically by docker-compose

# ── Service URLs (set automatically by docker-compose) ────────
ORCHESTRATOR_URL=http://orchestrator:8000
GEOINTEL_URL=http://geointel:8001
RISKCALC_URL=http://riskcalc:8002
GATE_URL=http://gate:8003
SUMMARIZER_URL=http://summarizer:8004
RECOMMENDER_URL=http://recommender:8005
```

**Minimum viable setup** (OFAC screening + risk scoring only, no AI features):
The deterministic score and rule-based mitigation actions work without an LLM key. Supply article excerpts directly when no `NEWSAPI_KEY` is available. If no usable evidence is available, the news assessment shows `UNKNOWN`.

---

## Risk Scoring Reference

### Thresholds

| Deterministic category | Score range |
|---|---|
| `HIGH` | ≥ 0.65 |
| `MEDIUM` | ≥ 0.40 and < 0.65 |
| `LOW` | < 0.40 |

The default relative weights are in [`config.py`](config.py). The `custom_weights` field can override the weights for applicable structured factors. The scoring response shows the effective weights after normalization.

### Component Score Maps

| Factor | Inputs → Score |
|---|---|
| **Financial Health** | Poor→0.85, Fair→0.45, Good→0.05 |
| **Cyber Posture** | Poor→0.85, Fair→0.40, Good→0.05 |
| **Lead-Time Variability** | High→0.80, Medium→0.40, Low→0.00 |
| **On-Time Delivery** | ≥95%→0.00, ≥85%→0.20, ≥70%→0.50, <70%→0.85 |
| **Order Fill Rate** | ≥95%→0.00, ≥85%→0.20, ≥70%→0.55, <70%→0.90 |
| **Audit Pass Rate** | ≥90%→0.00, ≥75%→0.30, ≥60%→0.60, <60%→0.90 |
| **Improvement Index** | ≥85%→0.00, ≥65%→0.30, ≥45%→0.60, <45%→0.85 |
| **Disruption Freq.** | 0→0.00, 1→0.25, 2–3→0.55, ≥4→0.90 |
| **Contract Expiry** | ≤30d→0.90, ≤90d→0.55, ≤180d→0.25, >180d→0.00 |

---

## API Reference

All endpoints are proxied through the BFF at `http://localhost:8006`. The frontend calls `/api/*` which nginx forwards to the BFF.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/login` | Validate username + password |
| `POST` | `/auth/verify-otp` | Verify TOTP code → returns JWT |
| `GET` | `/auth/qr-code` | Get QR code PNG for authenticator setup |
| `GET` | `/auth/me` | Validate current token |

### Core Analysis

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/analyze` | Assess deterministic and news-based risk and evaluate the Procurement Gate |
| `POST` | `/batch` | Screen all suppliers in the database |
| `POST` | `/recommend` | Generate recommendations on demand |

**`POST /analyze` — minimal payload:**
```json
{
  "company_name": "Acme Electronics Ltd",
  "country": "China",
  "single_source": false,
  "lead_time_weeks": 14
}
```

To supply coverage, include a `news_articles` array in the analysis request. Each article contains `title`, `url`, and an excerpt in `description`. It may also include `source` and `published_at`. The response returns `deterministic_risk` and `news_assessment` alongside the gate decision. Each news event includes citations.

**`POST /analyze` — expanded supplier payload:**
```json
{
  "company_name": "Acme Electronics Ltd",
  "country": "China",
  "geo_concentration": 0.55,
  "single_source": true,
  "lead_time_weeks": 14,
  "include_summary": true,
  "include_recommendations": true,
  "financial_health": "Fair",
  "on_time_delivery_rate": 82.5,
  "contract_expiry": "2025-09-30",
  "tier_level": "Tier 2",
  "order_fill_rate": 78.0,
  "lead_time_variability": "High",
  "audit_pass_rate": 71.0,
  "improvement_index": 55.0,
  "cyber_posture": "Fair",
  "disruption_frequency": 2,
  "annual_spend_usd": 4500000,
  "inventory_buffer_days": 21,
  "has_rto_defined": false,
  "company_name_buyer": "GlobalTech Manufacturing",
  "company_industry": "Electronics"
}
```

### Suppliers & Portfolio

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/suppliers/onboarded` | List all onboarded suppliers |
| `POST` | `/suppliers/onboarded` | Add or update a supplier |
| `DELETE` | `/suppliers/onboarded/{id}` | Remove a supplier |
| `POST` | `/suppliers/excel-upload` | Bulk import from Excel file |
| `GET` | `/suppliers/excel-template` | Download the import template |
| `GET` | `/portfolio` | Aggregate portfolio risk dashboard data |
| `GET` | `/risky-suppliers` | HIGH + MEDIUM risk suppliers with recommendations |
| `GET` | `/audit-log` | Full screening history |

### Recommendations & Actions

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/recommendations/{supplier_name}` | Get stored recommendations |
| `POST` | `/recommendations/{supplier_name}/action-status` | Mark an action complete/incomplete |

**Action status payload:**
```json
{ "action_id": "immediate_0", "completed": true }
```

### Utilities

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | BFF + all agent health check |
| `POST` | `/pdf/generate` | Generate branded PDF risk report |
| `GET` | `/profile` | Get company profile |
| `POST` | `/profile` | Save company profile |

### GeoIntel Direct Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `http://localhost:8001/screen` | Screen a supplier (OFAC + news + 50% rule) |
| `POST` | `http://localhost:8001/refresh-sdn` | Force re-download SDN list from OFAC |
| `GET` | `http://localhost:8001/health` | SDN record count + list age in days |

---

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| **Frontend** | React + Vite + Tailwind CSS | 18.3 / 5.3 / 3.4 |
| **State** | Zustand | 4.5 |
| **Charts** | Recharts | 2.12 |
| **Backend** | FastAPI + Uvicorn | 0.135 / 0.41 |
| **Validation** | Pydantic | 2.12 |
| **LLM** | Groq (Llama 3.3 70B Versatile) | — |
| **Fuzzy Match** | RapidFuzz | 3.14 |
| **News** | NewsAPI Python | 0.2.7 |
| **Web Search** | Serper API | — |
| **PDF** | ReportLab | 4.4 |
| **Auth** | PyJWT + PyOTP | 2.12 / 2.9 |
| **Database** | SQLite | 3 |
| **Containers** | Docker + Docker Compose | — |
| **Web Server** | nginx | (alpine) |

---

## Pipeline Timing

RiskCalc, news analysis, and screening start together. The recommendation specialists also run in parallel. End-to-end latency depends on configured providers and whether the request includes a summary and recommendations.

## Configuration

All tunable parameters live in [`config.py`](config.py). No service restart required for local development changes.

```python
# Risk thresholds
HIGH_THRESHOLD   = 0.65   # score >= this → HIGH / REQUIRES_APPROVAL
MEDIUM_THRESHOLD = 0.40   # score >= this → MEDIUM; below → LOW

# OFAC screening
OFAC_SIMILARITY_THRESHOLD = 85   # minimum fuzzy-match score (0–100)
OFAC_MAX_MATCHES           = 10  # maximum SDN matches returned per query

# Trend detection
TREND_DETERIORATING_DELTA =  0.05   # score rose by >= this → DETERIORATING
TREND_IMPROVING_DELTA     = -0.05   # score fell by >= this → IMPROVING
```

Country risk scores and industry certification mappings are also defined in `config.py` and used by the GeoIntel and Recommender agents respectively.

---

## Graceful Degradation

SupplyShield is designed to produce value at every level of API key availability:

| APIs configured | Features available |
|---|---|
| None | OFAC list screening, deterministic scoring, supplied news assessment, procurement gate, rule-based summary and mitigation |
| + `NEWSAPI_KEY` | + Automatic article retrieval |
| + `SERPER_API_KEY` | + Alternative supplier search |
| + `GROQ_API_KEY` | + LLM-assisted news and mitigation analysis and an AI executive brief |
| All | Full platform |

---

## Roadmap

- [ ] Multi-tenant SaaS with organization-scoped supplier portfolios
- [ ] Predictive risk scoring via time-series trend analysis
- [ ] SAP Ariba and Oracle Procurement Cloud webhook connectors
- [ ] Regulatory expansion: EU CBAM carbon risk scoring, Japan ESPA conflict mineral tracking
- [ ] PostgreSQL backend with connection pooling for production scale
- [ ] Real-time OFAC SDN webhook (replace 7-day polling with push updates)
- [ ] Async streaming for LLM responses to reduce perceived latency

---

## Author

**Kavish Jain** — Economics, Indian Institute of Technology Roorkee
Built for Microsoft AI Unlocked Hackathon · Challenge Track 4

> *Information asymmetry is a market failure. Multi-agent systems are uniquely positioned to correct it.*

---

*MIT License*
