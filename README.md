# 🚀 TradeSignal AI 🌍📈🤖

> A fullstack, AI-driven trading-analysis platform that reads the **Gold & Forex**
> markets top-down across five timeframes, generates structured trade signals
> (Entry · SL · TP1 · TP2 · TP3), and — the part most signal apps skip — **measures
> its own track record** so the AI's quality can be *proven*, not just claimed.

<!-- Badges: swap the repo slug once published. Static badges render offline; wire the CI one up after adding the workflow in DEPLOYMENT.md. -->
![Backend](https://img.shields.io/badge/backend-FastAPI%20%7C%20Python%203.12-009688)
![Frontend](https://img.shields.io/badge/frontend-Next.js%2016%20%7C%20React%2019%20%7C%20TS-000000)
![Database](https://img.shields.io/badge/database-PostgreSQL%2016-336791)
![Tests](https://img.shields.io/badge/tests-~530%20backend%20%C2%B7%20146%20frontend-brightgreen)
![AI](https://img.shields.io/badge/AI-Groq%20%2F%20Anthropic%20(provider--switched)-8A2BE2)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## 🔎 TL;DR for the reader in a hurry
This repo is a **production-shaped** system, not a tutorial toy:
- **~680 automated tests** (≈530 backend `pytest` + 146 frontend Vitest/RTL, plus Playwright route smoke) with `ruff`, `pyright`, and strict-TS/ESLint gates.
- **Enforced MVC layering** on the backend — the import rules between `views → controllers → services → repositories` are written down *and* honoured, so the app is testable and deployable in pieces.
- **Pure, IO-free domain cores** (outcome evaluation, performance/calibration maths, position sizing, the signal-quality gate) — fully **back-testable without a network or an AI key**.
- **Provider Pattern everywhere** (AI, market data, calendar, notifier) — swap Groq↔Anthropic or add a data source by adding a file and an env var, with **zero controller changes**.
- **A real feedback loop**: every signal's outcome is recorded, aggregated into win-rate / profit-factor / **confidence calibration**, and fed *back into the prompt* so the model calibrates against its own results.
- **Real-time** Server-Sent Events + optional Telegram delivery, **fail-soft** everywhere (a provider outage degrades gracefully; it never fails a run).

> 📖 The deep engineering story lives in [`backend/README.md`](backend/README.md),
> [`frontend/README.md`](frontend/README.md), and [`PROJECT_DESCRIPTION.md`](PROJECT_DESCRIPTION.md).

## 🌐 Live Demo & Screenshots
- **Live app:** _add your Vercel URL here after deploying_ → see [`DEPLOYMENT.md`](DEPLOYMENT.md)
- **API docs (dev):** `/api/docs` (Swagger) · `/api/redoc` · `/api/openapi.json`
- **Screenshots:** drop a few PNGs in `docs/screenshots/` and embed them here — the dashboard, the `/performance` calibration chart, and a signal detail are the three that sell the project fastest.

<!--
![Dashboard](docs/screenshots/dashboard.png)
![Performance & calibration](docs/screenshots/performance.png)
![Signal detail](docs/screenshots/signal-detail.png)
-->

## 🧠 What it actually does
For each active pair, on a schedule:
1. **Fetches OHLCV** across `5m → 1d` (Twelve Data), with a **bar-close-aligned cache** so slow frames aren't re-fetched — a full multi-timeframe cycle fits inside the free-tier budget.
2. **Computes indicators** per timeframe (RSI, MACD, EMA/SMA, Bollinger, ATR, ADX, regime, divergence) and market **structure** (swing highs/lows, support/resistance, premium/discount).
3. **Asks an AI** (Smart-Money, trap-aware persona) for **two ideas per pair** — a **scalp** and a **swing** — always directional, with uncertainty expressed as a low `confidence`, never as a refusal to trade.
4. **Gates** each idea through a deterministic **SignalGate** (reward:risk floor, trend agreement, news blackout) that decides whether a bias is *actually tradeable*.
5. **Tracks the outcome** of every signal against fresh candles (TP/SL/expiry, realized R, MFE/MAE) and rolls it up into a **track record + calibration curve**.
6. **Pushes** updates live (SSE) and optionally to **Telegram**, and can size the trade to your account (`POST /risk/position-size`).

## 🧱 Monorepo Structure
```text
TradeSignalApp/
├── PROJECT_DESCRIPTION.md      # full product + architecture spec
├── DEPLOYMENT.md               # free-tier "put it online" runbook (Vercel + Render + Neon)
├── README.md                   # you are here
├── frontend/                   # Next.js 16 + React 19 + TS + Tailwind 4
│   ├── README.md
│   └── src/
└── backend/                    # FastAPI + SQLAlchemy 2.0 (async) + PostgreSQL 16
    ├── README.md
    ├── app/
    ├── migrations/
    └── tests/
```

## 🏗️ Architecture at a glance
```
                         ┌─────────────────────────────────────────────┐
Twelve Data ── candles ─▶│  APScheduler ── AnalysisJob / OutcomeJob     │
                         │        │ (error-isolating wrappers)          │
Groq / Anthropic ◀─ AI ─│        ▼                                      │
                         │  Controllers (own tx boundaries)             │
                         │   fetch → indicators → structure → AI →      │
                         │   gate → persist → publish event             │
                         └───────┬──────────────────────┬───────────────┘
                                 │                       │
                          PostgreSQL 16            in-proc Event Bus
                          (signals, runs,           │        │
                           outcomes, cost)          ▼        ▼
                                 │              SSE /stream   Telegram
                                 ▼                  │
                     FastAPI /api/v1 ◀────── Next.js frontend (Vercel)
                     (envelope + central          React Query · Zustand
                      error handling)             lightweight-charts
```
Every external integration sits behind an **ABC + factory**; every "maths" service is a **pure function**. That combination is what keeps ~680 tests fast and network-free.

## 🛠️ Core Stack
- 🎨 **Frontend:** Next.js 16 · React 19 · TypeScript · Tailwind 4 · Zustand · React Query · lightweight-charts (Vitest + RTL + Playwright)
- ⚙️ **Backend:** FastAPI · SQLAlchemy 2.0 async · PostgreSQL 16 · Alembic · APScheduler (pytest + ruff + pyright)
- 🧠 **AI:** Groq (dev, free) / Anthropic (prod) via a Provider Pattern, env-switched, with **native structured output** (Anthropic tool-use / Groq JSON-mode)
- 📊 **Data:** Twelve Data (multi-timeframe OHLCV) behind a caching provider

## 📍 Status — Phase 1.5 shipped ✅
Everything below is **built, tested, and merged** (see the per-iteration checklists in the sub-READMEs):

| Capability | Backend | Frontend |
|---|---|---|
| 🎯 Signal engine (dual scalp+swing, multi-timeframe, keep/adjust loop) | It. 1–6 ✅ | It. 1–8 ✅ |
| 📈 Outcome tracking (realized R, MFE/MAE, TP/SL/expiry) | It. 7 ✅ | It. 9 ✅ |
| 📊 Performance & **confidence calibration** + equity curve | It. 8 ✅ | It. 10 ✅ |
| 🧠 Smarter/cheaper AI (self-feedback prompt, structured output, cost tracking) | It. 9 ✅ | It. 13 ✅ |
| 📰 Macro / economic-calendar awareness + deterministic quality gate | It. 10 ✅ | It. 13 ✅ |
| ⚡ Real-time SSE + Telegram notifications | It. 11 ✅ | It. 11 ✅ |
| 🛡️ Risk & position sizing | It. 12 ✅ | It. 12 ✅ |

**Backend ≈ 203 story points · Frontend ≈ 206 story points · ~680 automated tests green.**

### 🥇 Current trading focus
Trading is scoped to **XAUUSD (Gold)** for now — the Twelve Data free tier's per-minute
limit is consumed by the multi-timeframe fetch for a single pair. The architecture stays
**fully multi-pair**; only `ACTIVE_PAIRS` is narrowed and nothing hard-codes Gold.

## 🏁 Quick Start
Two terminals from the repo root. Full, copy-pasteable commands (Bash **and** PowerShell)
live in the sub-READMEs; the short version:

```bash
# 1) Backend  (http://localhost:8000)
cd backend
cp .env.example .env            # then fill DATABASE_URL (+ AI_API_KEY / TWELVE_DATA_API_KEY for live)
python -m venv .venv && source .venv/Scripts/activate   # PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
alembic upgrade head
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# 2) Frontend  (http://localhost:3000)
cd frontend
npm install
npm run dev -- --hostname 127.0.0.1 --port 3000
```

- 🩺 Health: <http://localhost:8000/api/v1/health>
- 📚 Swagger: <http://localhost:8000/api/docs>
- 👉 Detailed setup: [`backend/README.md`](backend/README.md) · [`frontend/README.md`](frontend/README.md)

## 🚀 Deploy it (free)
Want it online 24/7 for long-run testing without a budget? There's a full senior-DevOps
runbook — **Vercel (frontend) + Render (backend) + Neon (Postgres)**, all free tiers,
including how to keep the scheduler alive on a sleeping free instance:
👉 **[`DEPLOYMENT.md`](DEPLOYMENT.md)**

## 🧪 Verification
```bash
# Backend
cd backend && pytest && ruff check . && ruff format --check .
# Frontend
cd frontend && npm run check      # typecheck + lint + vitest + build
```

## 🗺️ Roadmap (next phases)
- 👥 **Phase 2:** Auth (JWT) + subscriptions (Stripe) + admin dashboard
- 🔁 **Phase 2:** Backtesting module — replay the pure evaluators over historical data
- 📱 **Phase 3:** Mobile app (React Native / Expo) — the `services/`, `hooks/`, `types/` split is already mobile-ready
- 🐳 **DevOps:** Docker/compose polish (deferred until the deploy target settled — see [`DEPLOYMENT.md`](DEPLOYMENT.md))

## 📄 License
Released under the **MIT License** — see [`LICENSE`](LICENSE). _(Update the copyright holder
name in that file if it doesn't match how you want to be credited.)_

---

*Built as a portfolio-grade, production-shaped system. If you're reviewing this to evaluate
my work: start with the "Engineering highlights" TL;DR above, then the layering rules and
"Captured decisions" sections in [`backend/README.md`](backend/README.md).* 🔥
