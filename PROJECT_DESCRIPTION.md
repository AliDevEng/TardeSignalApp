# TradeSignal AI — Project Description

> An AI-driven trading-analysis platform that automatically analyzes the gold and
> Forex markets, generates professional trade signals (Entry, SL, TP1, TP2, TP3),
> and **measures its own track record** so quality can be proven — not just claimed.

> **Status:** This document describes the **shipped** implementation. **Phase 1.5 is
> complete** — backend Iterations 1–12 (~203 points) and frontend Iterations 1–13
> (~206 points) are all built, tested, and merged. What remains is Phase 2+ (auth,
> subscriptions, backtesting, mobile), clearly marked *(future — Phase 2/3)*.
>
> 🚀 Putting it online for free is documented in the repo-root [`DEPLOYMENT.md`](DEPLOYMENT.md).

---

## 1. Project Overview

TradeSignal AI is a fullstack web application that automatically pulls market data
for a trading pair across **multiple timeframes** (5m, 15m, 1h, 4h, 1d), computes
technical indicators and market structure per timeframe, and sends it all to an AI
model for a **top-down, multi-timeframe analysis**.

Unlike a simple "buy/sell/neutral" system, the platform runs in an **always-on**
mode: for every run the AI produces *two* directional ideas per pair — a short-term
**scalp** (framed on the lower timeframes, tight stop, near targets) and a **swing**
(framed on the higher timeframes, wider stop, extended targets). Lack of conviction
is expressed as a **low confidence value**, never as a refusal to trade. Each open
signal is fed back into the next run so the model can **keep or adjust** the idea
against fresh data — and every closed signal's real outcome is fed back into the
prompt so the model calibrates against its *own* results.

A directional bias is not automatically a trade: a deterministic **SignalGate**
decides whether each idea is actually **actionable** (reward:risk floor, trend
agreement, news blackout), and every signal's **outcome** is tracked against fresh
candles and aggregated into a win-rate / profit-factor / **confidence-calibration**
track record.

### Current focus: Gold only (XAUUSD)
Twelve Data's free tier has a per-minute limit that is consumed by the
multi-timeframe fetch for a single pair (five calls per pair per run). For now
`ACTIVE_PAIRS` is therefore narrowed to **XAUUSD**. The architecture remains fully
multi-pair — nothing hard-codes gold; only the active set is narrowed.

### Business goals
- **Phase 1:** A working product with automated signal generation *(done)*
- **Phase 1.5:** A measurable, self-improving, real-time platform *(done — see §14)*
- **Phase 2:** User registration and paid subscriptions *(future)*
- **Phase 3:** Mobile app (React Native / Expo) *(future)*

---

## 2. Tech Stack

### Frontend
| Component | Choice | Rationale |
|---|---|---|
| Framework | Next.js 16 (App Router) | SSR for SEO, file-based routing, Vercel deploy |
| Language | TypeScript | Type safety, code quality, auto-completion |
| Styling | Tailwind CSS 4 | Utility-first, fast development |
| Charts | Lightweight Charts (TradingView) | Professional financial charts |
| State | Zustand | Simple, scalable state management + `localStorage` persistence |
| HTTP client | Axios + React Query | Caching, loading states, auto-refresh, error handling |
| Forms | React Hook Form + Zod | Validation with TypeScript integration |
| Icons | lucide-react | Consistent icon set |
| Tests | Vitest + React Testing Library + Playwright | Unit/component + route smoke |

### Backend
| Component | Choice | Rationale |
|---|---|---|
| Framework | Python 3.12+ + FastAPI | Async, fast, automatic OpenAPI docs |
| Scheduling | APScheduler | Runs analysis + outcome jobs on cadence, no Redis required |
| Indicators | pandas-ta-classic | RSI, MACD, EMA/SMA, Bollinger, ATR, ADX |
| ORM | SQLAlchemy 2.0 (async) | Database-agnostic, async sessions |
| Migrations | Alembic | Schema version control |
| Validation | Pydantic v2 + pydantic-settings | Request/response validation, fail-fast config |

### AI layer
| Component | Choice | Rationale |
|---|---|---|
| Dev model | Groq API (Llama 3.3 70B) | Free during development, fast |
| Prod model | Claude Sonnet (Anthropic) | Strong reasoning, native structured output |
| Strategy | Provider Pattern + env-var switching | Swap models without code changes |
| Output | Anthropic tool-use / Groq JSON-mode | Schema-validated replies; tolerant JSON extraction as fallback |

### Data source
| Component | Choice | Rationale |
|---|---|---|
| Market data | Twelve Data API | Supports XAUUSD and more, free tier |
| Format | OHLCV per timeframe | Multi-timeframe (5m → 1d) for scalp + swing |
| Caching | `CachingMarketDataProvider` | Bar-close-aligned reuse of slow frames — fits the free-tier budget |

### Database
| Component | Choice |
|---|---|
| Database | PostgreSQL 16 (JSONB, native enums) |
| Driver | asyncpg |

### DevOps
| Component | Choice |
|---|---|
| Frontend deploy | Vercel |
| Backend deploy | Render (free Web Service) — see [`DEPLOYMENT.md`](DEPLOYMENT.md) |
| Managed Postgres | Neon (free tier) |
| Environment | `.env` files per environment; secrets in each platform's env UI |
| Version control | GitHub (monorepo) |
| Containerization | Docker *(deferred — not needed for the Render native-Python deploy)* |

---

## 3. Project Structure (Monorepo — actual)

```
TradeSignalApp/
├── PROJECT_DESCRIPTION.md
├── DEPLOYMENT.md                   # free-tier deploy runbook
├── LICENSE                         # MIT
├── README.md
│
├── frontend/                       # Next.js 16 + React 19 + TypeScript
│   ├── README.md                   # Frontend plan + iterations
│   ├── package.json
│   ├── playwright.config.ts
│   ├── e2e/                         # Playwright route smoke
│   └── src/
│       ├── app/                    # App Router
│       │   ├── layout.tsx, page.tsx (dashboard), providers.tsx
│       │   ├── error.tsx, global-error.tsx, loading.tsx, not-found.tsx
│       │   ├── robots.ts, sitemap.ts
│       │   ├── dashboard/page.tsx
│       │   ├── signals/page.tsx + [signalId]/page.tsx
│       │   ├── closed/page.tsx              # track-record history
│       │   ├── performance/page.tsx         # win-rate, equity curve, calibration
│       │   ├── settings/page.tsx            # notification prefs + risk/account inputs
│       │   ├── system/page.tsx
│       │   ├── pairs/[symbol]/page.tsx
│       │   └── analysis/page.tsx + [runId]/page.tsx
│       ├── components/             # ui/, charts/, signals/, analysis/, calendar/,
│       │   │                       # dashboard/, health/, feedback/, common/
│       ├── hooks/                  # useTradeQueries, usePerformanceQuery, useEventStream,
│       │   │                       # usePositionSizeQuery, useCalendar, useHealthQuery, useNow
│       ├── lib/                    # formatters, trading, indicators, signalFilters,
│       │   │                       # signalMappers, performance, calibration, calendar,
│       │   │                       # stream, notifications, zodResolver, analytics, monitoring
│       ├── services/               # api.ts, tradeService, performanceService,
│       │   │                       # riskService, calendarService, healthService
│       ├── store/                  # signalStore, uiStore, notificationStore, toastStore,
│       │   │                       # accountStore, notificationPrefsStore, telegramStore,
│       │   │                       # calendarDismissStore
│       └── types/                  # signal, tradeApi, performance, api, health
│
└── backend/                        # Python + FastAPI
    ├── README.md                   # Backend plan + iterations
    ├── alembic.ini
    ├── requirements.txt / requirements-dev.txt
    ├── db/                          # Local bootstrap SQL + README
    │   ├── create_local_database.sql, seed_pairs.sql, check_database.sql
    ├── migrations/                  # Alembic (env.py + versions/ 0001..0006)
    ├── app/
    │   ├── __init__.py              # __version__
    │   ├── main.py                  # create_app() + lifespan
    │   ├── config.py                # Settings (typed, fail-fast)
    │   ├── timeframes.py            # timeframe ordering/granularity helpers
    │   ├── dependencies.py          # FastAPI deps (sessions, repos, controllers, app-state)
    │   ├── error_handlers.py        # Central exception→envelope mapping
    │   ├── logging_config.py
    │   │
    │   ├── models/                  # SQLAlchemy: base, pair, signal, analysis_run
    │   ├── schemas/                 # Pydantic: common, health, pair, signal, analysis,
    │   │                            #           performance, calendar, risk
    │   ├── controllers/             # analysis, signal, pair, analysis_run, outcome,
    │   │                            # performance, calendar, risk, results, exceptions
    │   ├── views/                   # Routers: health, signals, pairs, analysis,
    │   │                            #          performance, calendar, stream, risk
    │   ├── services/
    │   │   ├── market_data/         # Candle, MarketDataProvider ABC, TwelveData, Caching
    │   │   ├── indicators/          # IndicatorCalculator (pure) → IndicatorSnapshot
    │   │   ├── structure/           # StructureAnalyzer (pure: swing H/L, S/R, range)
    │   │   ├── signal_quality/      # SignalGate (pure: bias → actionable verdict + score)
    │   │   ├── outcome/             # OutcomeEvaluator (pure: candles → outcome + R/MFE/MAE)
    │   │   ├── performance/         # PerformanceCalculator (pure aggregator)
    │   │   ├── calendar/            # EconomicCalendarProvider ABC + null/static + factory
    │   │   ├── events/              # EventPublisher ABC + EventBus (SSE fan-out, replay)
    │   │   ├── notifications/       # Notifier ABC + Telegram, pure preferences, dispatcher
    │   │   ├── risk/                # contract specs + pure position_sizing
    │   │   └── ai/                  # AIProvider template + Groq/Anthropic, pricing, usage
    │   │       └── prompts/         # hedge_fund_analyst.md (editable persona)
    │   ├── tasks/                   # scheduler.py + analysis_job.py + outcome_job.py
    │   └── database/                # connection.py (Database adapter) + repository/
    └── tests/                       # unit/ + integration/  (~530 tests)
```

---

## 4. Database Schema

All money columns are `Numeric` (never `Float`) — float rounding compounds at the
pip level and can change a signal's reported Entry/SL/TP between writes.
`confidence` is stored as `Numeric(5,4)` in the range **0..1** (not 1-100). Status
and trigger fields are **native Postgres enums** so free-text writes are rejected at
the database layer. Six migrations (`0001`..`0006`) own the schema lifecycle.

### Table: `pairs`
```text
id              INTEGER PRIMARY KEY
symbol          VARCHAR(16) UNIQUE NOT NULL      -- "XAUUSD"
base_currency   VARCHAR(8)  NOT NULL             -- "XAU"
quote_currency  VARCHAR(8)  NOT NULL             -- "USD"
display_name    VARCHAR(64)                      -- "Gold / US Dollar"
is_active       BOOLEAN NOT NULL DEFAULT TRUE    -- soft-disable, preserves history
created_at / updated_at  TIMESTAMPTZ
-- Contract spec for position sizing (pip_value, min_lot, contract_size) lives in an
-- in-code ContractSpec lookup (services/risk/contracts.py) behind a seam, promotable
-- onto this table later — no migration for a single instrument.
```

### Table: `analysis_runs`
```text
id               UUID PRIMARY KEY
status           ENUM analysis_run_status         -- pending|running|success|partial|failed
trigger          ENUM analysis_run_trigger        -- scheduler|manual
timeframe        VARCHAR(8) NOT NULL              -- primary (decision) timeframe
candle_count     INTEGER NOT NULL
started_at       TIMESTAMPTZ NOT NULL
finished_at      TIMESTAMPTZ                      -- CHECK: >= started_at
pairs_processed  INTEGER NOT NULL DEFAULT 0       -- CHECK: >= 0
pairs_failed     INTEGER NOT NULL DEFAULT 0       -- CHECK: >= 0
ai_provider      VARCHAR(32)                      -- snapshot for traceability
ai_model         VARCHAR(64)
prompt_tokens    INTEGER                          -- AI cost/usage (0005), nullable, CHECK >= 0
completion_tokens INTEGER                         -- nullable, CHECK >= 0
cost_usd         NUMERIC(12,6)                    -- nullable, CHECK >= 0
error_message    TEXT
created_at / updated_at  TIMESTAMPTZ
```
`status = partial` is deliberately distinct from `failed`: a run that succeeded for
some pairs but failed on others should not be reported as a total miss.

### Table: `signals`
```text
id                 UUID PRIMARY KEY
pair_id            INTEGER REFERENCES pairs(id) ON DELETE CASCADE
analysis_run_id    UUID REFERENCES analysis_runs(id) ON DELETE SET NULL
direction          ENUM signal_direction          -- buy|sell|neutral
signal_type        ENUM signal_type               -- scalp|swing
confidence         NUMERIC(5,4) NOT NULL          -- CHECK: 0..1
entry_price        NUMERIC(20,8) NOT NULL         -- CHECK: > 0
stop_loss          NUMERIC(20,8)
take_profit        NUMERIC(20,8)                  -- TP1
take_profit_2      NUMERIC(20,8)                  -- TP2
take_profit_3      NUMERIC(20,8)                  -- TP3
timeframe          VARCHAR(8) NOT NULL            -- timeframe the signal was framed on
rationale          TEXT                           -- the AI's desk note
indicators_snapshot JSONB                         -- indicators per timeframe, for back-test
generated_at       TIMESTAMPTZ NOT NULL
expires_at         TIMESTAMPTZ                    -- drives freshness badge + retention
ai_provider        VARCHAR(32)
ai_model           VARCHAR(64)
created_at / updated_at  TIMESTAMPTZ

-- Outcome tracking (migration 0004):
outcome            ENUM signal_outcome   -- open|hit_tp1|hit_tp2|hit_tp3|hit_sl|expired|cancelled
closed_at          TIMESTAMPTZ
realized_r         NUMERIC(12,4)         -- actual R multiple (+2.3 / -1.0)
mfe / mae          NUMERIC               -- max favourable / adverse excursion (in R)
last_evaluated_at  TIMESTAMPTZ

-- Quality gate (migration 0006):
should_trade       BOOLEAN NOT NULL DEFAULT TRUE  -- the actionable flag (indexed)
quality_score      NUMERIC               -- CHECK: 0..1
quality_snapshot   JSONB                 -- reward:risk, gate reasons, model self-reported risks
```
Key constraints:
- `UNIQUE(pair_id, analysis_run_id, signal_type)` — a run produces at most one
  scalp + one swing per pair.
- Indexes `(pair_id, generated_at)`, `ix_signals_outcome`, and `ix_signals_should_trade`
  serve "latest signal(s) for pair X", outcome filters, and actionable queries.

---

## 5. MVC Architecture and Data Flow

### Layering rules
| Layer | May import | May NOT import |
|---|---|---|
| `schemas/` | pydantic, stdlib | fastapi, sqlalchemy, services |
| `dependencies.py` | fastapi, schemas, config, controllers, repositories | — |
| `views/` | dependencies, schemas, controllers | services/database directly |
| `controllers/` | services, repositories, schemas, models | views, fastapi |
| `services/` | stdlib, SDKs, schemas | views, controllers |
| `tasks/` | controllers, config | views, fastapi |

Pure-computation services (`outcome`, `performance`, `structure`, `signal_quality`,
`risk`) take and return plain value objects — no ORM rows, no IO — so the maths is
unit-tested directly and is fully back-testable.

### Analysis flow (automatic, every N minutes)
```
APScheduler → AnalysisJob (error-isolating wrapper)
    │
    ▼
AnalysisController.run_analysis()
    │  Phase 1 (short tx): open a RUNNING row + snapshot active pairs, their open
    │          scalp/swing signals (keep/adjust), and recent closed results (feedback);
    │          fetch upcoming high-impact events once for the run
    │
    ├─ Phase 2 (no DB, all network IO) — per pair:
    │     for each timeframe in scalp∪swing frames (cached where fresh):
    │        MarketDataProvider.fetch_candles()  → Twelve Data
    │        IndicatorCalculator.compute()       → IndicatorSnapshot (pure)
    │        StructureAnalyzer.analyze()          → swing H/L, S/R, range (pure)
    │     AIProvider.analyze(AnalysisContext)    → DualSignalDraft (scalp + swing)
    │     SignalGate.evaluate()                   → actionable verdict + quality score (pure)
    │
    └─ Phase 3 (one tx): write signals + gate verdict, stamp terminal status
            (SUCCESS/PARTIAL/FAILED), then publish signal.created / run.finished
```
No transaction is held open across network IO; per-pair failures are isolated. Events
are published only **after** the commit, so the stream never announces a signal that
didn't land.

### Outcome flow (own cadence, `OUTCOME_INTERVAL_MINUTES`)
```
APScheduler → OutcomeJob (error-isolating wrapper)
    │
    ├─ one cheap candle fetch per active pair (lowest timeframe, owning no session)
    ├─ load open signals
    ├─ OutcomeEvaluator (pure): SL/TP touch order, realized R, MFE/MAE per signal
    └─ persist outcomes in one transaction, then publish signal.closed
```

### API request flow (frontend → backend)
```
Next.js  →  GET /api/v1/signals?pair=XAUUSD&page=1&per_page=20&outcome=...
         →  GET /api/v1/signals/{id}
         →  GET /api/v1/pairs/{symbol}/signals
         →  GET /api/v1/analysis/runs[/{id}[/signals]]
         →  GET /api/v1/performance          (track record, calibration, equity)
         →  GET /api/v1/calendar             (upcoming high-impact events)
         →  GET /api/v1/stream  (SSE)         (real-time events)
         →  POST /api/v1/risk/position-size   (stateless sizing)
```

---

## 6. AI Analysis (multi-timeframe, dual signal)

The persona, method, and risk rules live in an **editable Markdown file**
(`app/services/ai/prompts/hedge_fund_analyst.md`) so prompt tuning requires no code
change. The strict JSON **output contract**, by contrast, is built in code
(`BaseAIProvider._build_system_prompt`) so the documented keys can never drift from
the `DualSignalDraft` schema they must satisfy.

**System prompt (summary):** a senior portfolio manager on a macro/FX & precious-
metals desk, hardened into a **Smart-Money, trap-aware** persona. Reads the tape
**top-down** across timeframes (highest = context, lowest = timing), reasons over
premium/discount location, liquidity (sweeps, stop-hunts), close-confirmed structure
shifts (BOS/CHoCH), and order-block / fair-value-gap entries with liquidity-aware
stops. Runs **always-on**: always produces two directional ideas (scalp + swing),
never sits flat, expresses uncertainty as a low `confidence`, never invents levels
that aren't in the input, and keeps/adjusts open signals.

**User prompt (per analysis, built in `_build_user_prompt`):**
- Instrument + primary (decision) timeframe.
- Per timeframe (highest → lowest), role-labelled `[SCALP frame]`/`[SWING frame]`/
  `[SCALP+SWING frame]`: indicator snapshot (with momentum trajectory + regime) +
  the structure levels + the most recent ~20 candles (`AI_PROMPT_CANDLE_WINDOW`).
- The pair's currently-open scalp/swing signals (KEEP/ADJUST context).
- A compact "recent performance on this pair/style" block (hit-rate, avg R,
  confidence bias) so the model calibrates against its own track record — omitted
  entirely at a cold start.
- Upcoming high-impact events for the instrument (when the calendar is enabled).

**Output contract (strict JSON):**
```jsonc
{
  "scalp": {
    "direction": "buy" | "sell",          // never "neutral"
    "confidence": 0.0-1.0,
    "entry": number,
    "stop_loss": number,
    "take_profits": [number, ...],        // 1..3, ordered TP1..TP3
    "risks": ["how this trade could fail", ...],
    "rationale": "short desk note"
  },
  "swing": { ... same shape ... }
}
```
Replies use each provider's **native structured output** (Anthropic forces a single
tool whose `input_schema` is the `DualSignalDraft` JSON schema; Groq uses JSON-mode),
with the base's tolerant regex extraction + Pydantic validation as defence-in-depth
and fallback. Each signal must be directional (buy/sell) with an entry price,
otherwise *that pair* fails for *that run* (per-pair isolation). Whether a valid bias
is *actionable* is owned by the deterministic `SignalGate`, not the model's
self-report.

---

## 7. Provider Strategy (env switching)

The backend chooses its AI, market-data, calendar, and notification providers via
environment variables — no code change to swap. Each external integration implements
an abstract base class and is constructed by a factory.

```env
# Development
AI_PROVIDER=groq
AI_MODEL=llama-3.3-70b-versatile

# Production
AI_PROVIDER=anthropic
AI_MODEL=claude-sonnet-4-6
```

`BaseAIProvider` (Template Method) owns prompt building, JSON extraction, validation,
usage/`CompletionResult` shaping, and the "a directional signal needs an entry" rule
— *once*. Each concrete provider implements only `_complete()` and translates its SDK
errors into `AIRequestError`. The same ABC + factory pattern backs market data
(`TwelveDataProvider`, `CachingMarketDataProvider`), the economic calendar
(`null`/`static`), notifications (`NullNotifier`/`TelegramNotifier`), and the event
bus (`NullEventBus`/`EventBus`) — so a new provider or a Redis/NATS scale-out backend
is a new file, zero change in controllers.

---

## 8. API Endpoints (v1)

Every response follows a shared envelope (`{"success": true, "data": ...}` or
`{"success": false, "error": {...}}`), except `/health`, which returns the health
document directly so external monitors can ingest it unwrapped.

### Signals
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/signals` | Paginated list; filters `?pair=`, `?run_id=`, `?signal_type=`, `?outcome=` |
| GET | `/api/v1/signals/{signal_id}` | Single signal with full rationale (404 if unknown) |

### Pairs
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/pairs` | All pairs; `?include_inactive=` |
| GET | `/api/v1/pairs/{symbol}` | Info about a specific pair (404 if unknown) |
| GET | `/api/v1/pairs/{symbol}/signals` | Latest signals for the pair; `?limit=` |

### Analysis, performance & system
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/health` | Health (DB, scheduler, market_data, ai_provider, notifications) |
| GET | `/api/v1/analysis/runs` | Paginated run ledger; `?status=` |
| GET | `/api/v1/analysis/runs/{run_id}` | Single run incl. token usage + `cost_usd` (404 if unknown) |
| GET | `/api/v1/analysis/runs/{run_id}/signals` | Signals per run |
| POST | `/api/v1/analysis/runs` | Manual trigger → `202` + background job |
| GET | `/api/v1/performance` | Track record, calibration, equity curve; `?pair=`/`?signal_type=`/`?from=`/`?to=` |
| GET | `/api/v1/calendar` | Upcoming high-impact events; `?within_hours=` (1..168, default 24) |
| GET | `/api/v1/stream` (SSE) | Live `signal.created`/`signal.closed`/`run.finished`; `Last-Event-ID` resume |
| POST | `/api/v1/risk/position-size` | Stateless sizing (lots, real risk, R:R + profit per TP); 404 for unknown instrument |

---

## 9. Frontend — Pages and Components

### Pages (actual routes)
| Page | Route | Content |
|---|---|---|
| Dashboard | `/` and `/dashboard` | Luxury fintech ops dashboard, live endpoints, economic-calendar strip |
| Signals | `/signals` | Browse all signals, URL-synced filters + pagination + outcome filter |
| Signal detail | `/signals/[signalId]` | Full signal: level map, indicators panel, rationale, position sizing |
| Closed | `/closed` | Track-record history (closed count, win-rate, W/L, net R) |
| Performance | `/performance` | Win-rate, profit factor, expectancy, equity curve, confidence calibration |
| Pair detail | `/pairs/[symbol]` | Latest signals + levels for a pair |
| Analysis runs | `/analysis` | Run ledger (status filter, pagination) |
| Run detail | `/analysis/[runId]` | A run's signals + metadata + AI token usage/cost |
| Settings | `/settings` | Notification preferences, Telegram helper, risk/account inputs |

### Key components (actual)
- **SignalCard / SignalList / SignalBadge** — compact signal view (direction, Entry,
  SL, TP1-3, confidence, freshness badge, entry→SL/TP distance in %), an **outcome
  badge** (`✓ TP2 +2.1R` / `✗ SL −1R` / `Open` / `Expired`), a **calibration hint**
  (realised hit-rate for the signal's confidence band), and an on-demand
  **PositionSizeWidget**.
- **SignalLevelMap / SignalOverlay** — %-positioned level map driven by signal levels
  + indicators (no OHLCV feed, so inherently responsive), with a reached-level marker.
- **IndicatorsPanel** — RSI/MACD/EMA/BB/ATR from `indicators_snapshot`.
- **EquityCurveChart / CalibrationChart** — cumulative-R equity curve
  (`lightweight-charts`) + predicted-vs-realised calibration bars.
- **EconomicCalendarBanner / EconomicEventStrip** — macro awareness from `/calendar`.
- **CommandPalette (Cmd/Ctrl+K)**, **NotificationBell**, **Toaster**, **LiveIndicator**
  — global search, notification feed, toasts, SSE connection state — fed by real-time
  SSE events (deduped against the poll-based notifier).
- **AppShell / DashboardShell** — navigation shell, breadcrumbs, active route.

State: Zustand stores (`signalStore`, `uiStore`, `notificationStore`, `toastStore`,
`accountStore`, `notificationPrefsStore`, `telegramStore`, `calendarDismissStore`)
with `localStorage` persistence. Data: React Query with `refetchInterval` +
SSE-driven cache invalidation and "updated X ago" timestamps.

---

## 10. Configuration and Environment Variables

### Backend (`.env`) — actual
```env
# App
APP_ENV=development                 # development|staging|production|test
APP_HOST=0.0.0.0
APP_PORT=8000
DEBUG=true
CORS_ALLOWED_ORIGINS=http://localhost:3000   # CSV; empty = CORS off

# Database
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/tradesignal
# DATABASE_POOL_SIZE=10 / DATABASE_MAX_OVERFLOW=20 / DATABASE_POOL_RECYCLE_SECONDS=1800

# AI
AI_PROVIDER=groq                    # groq|anthropic
AI_MODEL=llama-3.3-70b-versatile
AI_API_KEY=...
AI_PROMPT_CANDLE_WINDOW=20          # recent candles/timeframe — dominant prompt-size lever
# AI_TEMPERATURE=0.2 / AI_MAX_TOKENS=1024 / AI_TIMEOUT_SECONDS=30

# Market data
MARKET_DATA_PROVIDER=twelve_data
TWELVE_DATA_API_KEY=...
# MARKET_DATA_TIMEOUT_SECONDS=15 / MARKET_DATA_MAX_RETRIES=3

# Analysis (multi-timeframe, per-style frames)
ANALYSIS_INTERVAL_MINUTES=15
ANALYSIS_CANDLE_COUNT=200
ANALYSIS_TIMEFRAME=1h               # primary decision timeframe
SCALP_TIMEFRAMES=5m,15m,1h,4h       # scalp frames (union of the two sets is fetched)
SWING_TIMEFRAMES=4h,1d              # swing frames (shared 4h costs nothing extra)
ACTIVE_PAIRS=XAUUSD                 # Gold only for now (tier limit)

# Outcome tracking + signal lifetime
OUTCOME_INTERVAL_MINUTES=5          # sweep cadence for TP/SL/expiry detection
SIGNAL_SCALP_TTL_MINUTES=240        # 4h
SIGNAL_SWING_TTL_MINUTES=4320       # 3d

# Signal quality gate
MIN_REWARD_RISK=1.5                 # reward:risk-to-TP1 veto floor
QUALITY_TRADE_THRESHOLD=0.5         # blended quality a bias must clear to be actionable

# Economic calendar (news awareness) — off by default
ECONOMIC_CALENDAR_ENABLED=false
NEWS_BLACKOUT_MINUTES=60
# ECONOMIC_CALENDAR_EVENTS_JSON=[{"title":"CPI","currency":"USD","impact":"high","scheduled_at":"..."}]

# Real-time streaming (SSE)
# STREAM_HEARTBEAT_SECONDS=15 / STREAM_MAX_QUEUE=100 / STREAM_REPLAY_BUFFER=200

# Notifications (Telegram) — off by default
NOTIFICATIONS_ENABLED=false
# NOTIFICATION_PROVIDER=telegram / TELEGRAM_BOT_TOKEN=... / TELEGRAM_CHAT_ID=...
# NOTIFICATION_MIN_CONFIDENCE=0.7 / NOTIFICATION_SIGNAL_TYPES=scalp,swing
# NOTIFICATION_ONLY_ACTIONABLE=true / NOTIFICATION_ON_SIGNAL_CREATED=true / ..._CLOSED=true

# Scheduler
SCHEDULER_ENABLED=true              # run the jobs on exactly one instance
# SCHEDULER_TIMEZONE=UTC / SCHEDULER_MISFIRE_GRACE_SECONDS=60
```

### Frontend (`.env.local`)
```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
NEXT_PUBLIC_APP_NAME=TradeSignal AI
NEXT_PUBLIC_SITE_URL=http://localhost:3000   # for SEO/robots/sitemap
# NEXT_PUBLIC_STREAM_ENABLED=true            # SSE on by default
```

---

## 11. Local Run

### Database (PostgreSQL on Windows)
```powershell
cd backend
psql -U postgres -d postgres -f .\db\create_local_database.sql
alembic upgrade head
psql -U tradesignal_app -d tradesignal -f .\db\seed_pairs.sql
```

### Backend
```bash
cd backend
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
# API docs (dev): /api/docs, /api/redoc, /api/openapi.json
```

### Frontend
```bash
cd frontend
npm install
npm run dev -- --hostname 127.0.0.1 --port 3000
```

> **Deploying online (free):** see [`DEPLOYMENT.md`](DEPLOYMENT.md) — Vercel (frontend) +
> Render (backend) + Neon (Postgres). Docker (`docker-compose` for backend + postgres)
> remains *deferred* — the Render native-Python runtime doesn't need it.

---

## 12. Scalability Principles

- **Provider Pattern** — AI, market data, calendar, notifier, and the event bus behind
  abstract base classes. New provider (or a Redis/NATS bus for multi-replica scale-out)
  = new file, zero change in controllers.
- **Repository Pattern** — all database logic lives in the repository layer;
  controllers own transaction boundaries, repos only stage work.
- **Pure computation cores** — outcome, performance, structure, quality-gate, and
  position-sizing services are IO-free pure functions, so they're back-testable and
  cheap to trust.
- **API versioning** — everything under `/api/v1/`; breaking changes → `/api/v2/`.
- **Configuration via environment variables** — fail-fast `Settings`; a single
  mistyped line stops the process from starting.
- **JSONB for the indicator snapshot** — the full indicator set is stored per signal
  so models can be back-tested against historical inputs without re-fetching data.
- **Fail-soft everywhere** — a provider/calendar/Telegram outage degrades gracefully
  and never fails a run; the scheduler can run on exactly one instance in a scale-out.
- **Modular frontend** — `services/`, `hooks/`, `types/` are isolated and reusable
  for a future React Native app.

---

## 13. Quality and Verification

- **Backend:** `pytest` (~530 tests green at last verification — 531 through
  Iteration 12), `ruff check`/`ruff format --check` clean, `pyright` (basic). Tests
  cover config, schemas, repositories (SQL with literal binds), market data (httpx
  MockTransport), the caching provider, indicators, structure, the signal-quality
  gate, the outcome evaluator, the performance calculator, position sizing, AI
  providers (prompt/parse/structured-output/SDK error mapping), the event bus + SSE
  streaming loop, notifications + preferences, the scheduler lifecycle, controllers
  (unit + in-memory), and routes (integration via `app.dependency_overrides`).
- **Frontend:** Vitest + React Testing Library (146 unit/component tests) and
  Playwright (route smoke); `npm run check` runs typecheck + lint + vitest + build.
- **Deliberately deferred:** live-Postgres round-trips and real
  Twelve Data/Groq/Anthropic network calls are exercised via injected fakes/mocks.
  A live smoke test confirms graceful degradation (DB down → `503`, not `500`).

---

## 14. Roadmap Status — Phase 1.5 complete ✅

A product review on 2026-06-03 identified the core gap: the platform *generated*
signals but never *measured* them. The following iterations closed that gap and are
all shipped. The full task lists live in each README.

| # | Theme | Backend | Frontend | Value |
|---|---|---|---|---|
| — | **Signal-engine efficiency** (per-style frames + candle cache) | It. 6 ✅ | — | A full multi-timeframe cycle fits the free-tier budget |
| 1 | **Outcome tracking** (track record) | It. 7 ✅ | It. 9 ✅ | Win-rate & R become possible — the product's credibility |
| 2 | **Performance & calibration** | It. 8 ✅ | It. 10 ✅ | "When the AI says 80% — is it right?" Equity curve. |
| 3 | **Smarter/cheaper AI** | It. 9 ✅ | It. 13 ✅ | Track-record feedback in the prompt, structured output, cost tracking |
| 4 | **Macro/news awareness + quality gate** | It. 10 ✅ | It. 13 ✅ | Gold is driven by USD/CPI/Fed — the AI stops trading blind |
| 5 | **Real-time + notifications** | It. 11 ✅ | It. 11 ✅ | SSE push + Telegram — signals delivered instantly |
| 6 | **Risk & position sizing** | It. 12 ✅ | It. 12 ✅ | "How big a position?" — turns an idea into a concrete trade |

> Note: backend numbering shifted by one when the efficiency iteration was inserted as
> backend Iteration 6, so each measurement theme sits one higher than the original plan.

### Later phases (future work)
- User authentication (JWT + refresh tokens) — Phase 2
- Subscription management (Stripe) — Phase 2
- Backtesting module — replay the pure evaluators over historical data
- Mobile app (React Native + Expo)
- Admin dashboard for pairs/signals/runs
- Docker/containerization (deferred — not required for the current Render deploy)
- CI: a GitHub Actions workflow running both suites (snippet in `DEPLOYMENT.md` §9)

---

*Project description version 3.0 — TradeSignal AI (updated 2026-07-21). Reflects the
shipped Phase 1.5 platform: backend Iterations 1–12, frontend Iterations 1–13.*
