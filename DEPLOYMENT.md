# 🚀 Deploying TradeSignal AI for **free**

> Goal: get the whole platform online 24/7 so you (the only user, for now) can run it
> for weeks and shake out real-world bugs — **without spending a cent**. This is a
> senior-DevOps runbook: it explains not just the clicks, but *why*, and the two
> gotchas that bite every FastAPI-with-a-scheduler free deploy.

---

## 0. The shape of the problem
The app has **three moving parts**, and each maps to a different free service:

| Part | What it needs | Free host | Why |
|---|---|---|---|
| **Frontend** (Next.js) | CDN + SSR, a build step | **Vercel** | Made by Next.js's authors; zero-config, generous free tier |
| **Backend** (FastAPI + **APScheduler**) | A *long-running process* (not just request/response) | **Render** (Web Service, free) | Runs a real process; native Python runtime, no Docker needed |
| **Database** (PostgreSQL 16) | Managed Postgres, persistent | **Neon** | Serverless Postgres, generous free tier, keeps your data |

The **one non-obvious constraint**: this backend isn't a pure request/response API —
`APScheduler` fires the analysis + outcome jobs on a timer *inside the process*. Free
hosts **sleep idle services**, and a sleeping process runs no timers. Section 4 solves
that. Everything else is standard.

> 💡 Cost stays $0 by using **Groq** as the AI provider in production too (it has a free
> tier) and the **Twelve Data free key**. Both are already the defaults.

---

## 1. Database — Neon (Postgres) — ~5 min
1. Sign up at **neon.tech** → create a project (pick a region near your Render region, e.g. EU).
2. Copy the connection string. Neon gives you a `postgresql://…` URL. **This app uses the
   async driver**, so you must:
   - swap the scheme to `postgresql+asyncpg://`, and
   - hand SSL to asyncpg with **`?ssl=require`** (not `sslmode=require`, which asyncpg
     doesn't understand).

   ```text
   # Neon gives you:
   postgresql://user:pass@ep-xxx.eu-central-1.aws.neon.tech/tradesignal?sslmode=require

   # Use THIS as DATABASE_URL on Render:
   postgresql+asyncpg://user:pass@ep-xxx.eu-central-1.aws.neon.tech/tradesignal?ssl=require
   ```
3. That's it — **don't** run migrations manually here. The backend's start command
   (Section 3) runs `alembic upgrade head` on every deploy, which creates the schema on
   first boot. Seed the pairs afterward (Section 5).

> Neon auto-suspends the compute after inactivity and wakes on the next query (~1s). With
> the keep-warm ping from Section 4 hitting the DB every few minutes, it effectively stays hot.

---

## 2. Frontend — Vercel — ~5 min
1. Push this repo to GitHub (if it isn't already).
2. On **vercel.com** → *Add New Project* → import the repo.
3. **Root Directory:** set to **`frontend`** (this is a monorepo — Vercel must build only that folder).
4. Framework preset auto-detects **Next.js**. Leave build/output defaults.
5. **Environment Variables** (Production):
   ```env
   NEXT_PUBLIC_API_URL=https://<your-render-service>.onrender.com/api/v1
   NEXT_PUBLIC_APP_NAME=TradeSignal AI
   NEXT_PUBLIC_SITE_URL=https://<your-project>.vercel.app
   # NEXT_PUBLIC_STREAM_ENABLED=true   # SSE on by default
   ```
   You won't know the Render URL yet — deploy the backend first (Section 3), then come
   back and paste it, and **redeploy** the frontend so the vars bake in.
6. Deploy. Note the `*.vercel.app` URL — you'll need it for CORS in Section 3.

---

## 3. Backend — Render (Web Service) — ~10 min
1. On **render.com** → *New* → **Web Service** → connect the repo.
2. Settings:
   - **Root Directory:** `backend`
   - **Runtime:** Python (Render auto-detects `requirements.txt`)
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:**
     ```bash
     alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port $PORT
     ```
     > Render injects `$PORT`. Chaining `alembic upgrade head` makes every deploy
     > **self-migrating** — no manual DB step, and it's idempotent (no-op when up to date).
   - **Instance Type:** Free.
3. **Environment Variables** (Render dashboard → *Environment*). Never commit these:
   ```env
   APP_ENV=production
   DEBUG=false
   DATABASE_URL=postgresql+asyncpg://user:pass@ep-xxx…neon.tech/tradesignal?ssl=require

   # AI — Groq keeps it free. (Switch to anthropic + a claude model + its key for prod-grade reasoning.)
   AI_PROVIDER=groq
   AI_MODEL=llama-3.3-70b-versatile
   AI_API_KEY=<your-groq-key>

   MARKET_DATA_PROVIDER=twelve_data
   TWELVE_DATA_API_KEY=<your-twelve-data-key>

   # Lock CORS to your real frontend origin (no trailing slash).
   CORS_ALLOWED_ORIGINS=https://<your-project>.vercel.app

   ACTIVE_PAIRS=XAUUSD
   ANALYSIS_INTERVAL_MINUTES=15
   SCHEDULER_ENABLED=true
   ```
4. Deploy. Verify: `https://<service>.onrender.com/api/v1/health` should return `200`
   with `database: ok`. If `database: down`, re-check the `?ssl=require` and the
   `+asyncpg` scheme.
5. Go back to **Vercel**, set `NEXT_PUBLIC_API_URL` to this URL + `/api/v1`, and redeploy.

---

## 4. ⚠️ Keep the scheduler alive (the free-tier gotcha)
Render's **free Web Service spins down after ~15 minutes of no HTTP traffic** and cold-starts
(~50s) on the next request. While it's down, **APScheduler doesn't run** — so no new signals
and no outcome checks. Two ways to handle it; pick one:

### Option A (recommended) — keep it warm with a free pinger
Use a free uptime monitor to hit the health endpoint every ~10 minutes. That traffic keeps
Render awake, so the in-process scheduler fires normally, *and* it keeps Neon hot.
- **cron-job.org** or **UptimeRobot** (both free) → monitor `GET https://<service>.onrender.com/api/v1/health` every 10 min.
- `/health` is deliberately cheap (a `SELECT 1`) and returns the doc unwrapped — perfect for a monitor.

> This is the standard, legitimate free-tier pattern for a background-job service. For a
> single-user testing deployment it's ideal: warm process, live scheduler, $0.

### Option B — let it sleep, trigger analysis externally
Set `SCHEDULER_ENABLED=false` and drive runs from an **external cron** hitting the manual
trigger endpoint:
```
POST https://<service>.onrender.com/api/v1/analysis/runs
```
Trade-off: this triggers **analysis** but not the **outcome sweep** (that job only runs under
the internal scheduler), so your track record won't update until you also wake the service.
For measuring outcomes over time, **Option A is the better fit** — prefer it.

---

## 5. Seed the pairs (one-time)
The schema is created by migrations, but the tradable pairs are seeded separately. Easiest
path: run the seed against Neon from your laptop once.
```bash
# From the backend/ folder, using the plain (non-asyncpg) URL psql understands:
psql "postgresql://user:pass@ep-xxx…neon.tech/tradesignal?sslmode=require" -f db/seed_pairs.sql
```
(Neon's web SQL editor works too — paste the contents of `backend/db/seed_pairs.sql`.)
Confirm via `GET /api/v1/pairs`.

---

## 6. Post-deploy smoke test
```bash
BASE=https://<service>.onrender.com/api/v1
curl -s $BASE/health          # 200, database: ok, scheduler: ok
curl -s $BASE/pairs           # XAUUSD present
curl -s -X POST $BASE/analysis/runs   # 202 — kicks a run; watch /analysis/runs
```
Then open the Vercel URL: the dashboard should load live data, the header **Live** indicator
should go green (SSE connected), and a triggered run should surface a signal within a minute
or two.

---

## 7. Free-tier limits to keep in mind
- **Twelve Data (free):** ~8 requests/min. A single XAUUSD run uses ~5 (mitigated by the
  bar-close cache). Keeping `ACTIVE_PAIRS=XAUUSD` and `ANALYSIS_INTERVAL_MINUTES=15` stays
  comfortably under it. Adding pairs will blow the budget — see the rate-limit note in the project docs.
- **Groq (free):** rate-limited per-minute/day; the prompt is tuned to ~6k tokens/run to fit.
- **Render (free):** ~750 instance-hours/month — enough for one always-on service. Sleeps when idle (Section 4).
- **Neon (free):** generous storage + compute-hours; auto-suspends when idle.
- **Vercel (free):** ample for a single-user SSR app.

---

## 8. Security & hygiene (do these)
- **Secrets live only in each platform's env UI** — never in git. `.env` is git-ignored; keep it that way.
- Set `APP_ENV=production` and `DEBUG=false` in prod — this disables `/api/docs` and stops
  error messages leaking to clients (the error layer already redacts in non-dev).
- Keep `CORS_ALLOWED_ORIGINS` pinned to your exact Vercel origin — don't use `*`.
- Rotate the Groq / Twelve Data keys if they ever land in a screenshot or a log.

---

## 9. (Optional, high-ROI) Add CI — it reads as *professional*
You have ~680 tests and zero CI. A tiny GitHub Actions workflow that runs them on every push
is the single cheapest credibility upgrade for a portfolio repo (and gives you a green badge
for the README). Create `.github/workflows/ci.yml`:

```yaml
name: CI
on: [push, pull_request]
jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - working-directory: backend
        run: |
          pip install -r requirements-dev.txt
          ruff check .
          ruff format --check .
          pytest -q
  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "22" }
      - working-directory: frontend
        run: |
          npm ci
          npm run check
```
No DB is needed — the suites run against fakes/mocks by design (that architectural choice
pays off exactly here). Both Render and Vercel already auto-deploy on push, so this closes
the loop: **push → tests run → deploy**.

---

## 10. If you outgrow the free tier later
- **Always-on backend without the ping trick:** Render Starter (~$7/mo) removes the sleep, or
  **Fly.io** / **Koyeb** small instances.
- **Docker:** intentionally deferred (see `backend/README.md`, Iteration 5). Render's native
  Python runtime means you don't need it for this deploy; add a `Dockerfile` + `docker-compose`
  only when you want reproducible local infra or a host that requires an image.
- **Multi-pair:** needs a paid Twelve Data tier (or a second data provider behind the existing
  `MarketDataProvider` ABC — a new file, no controller changes).

---

### Recap
**Neon** (DB) → **Render** (backend, `alembic upgrade head && uvicorn … --port $PORT`) →
**Vercel** (frontend, root dir `frontend`) → **cron-job.org** ping every 10 min to keep the
scheduler warm. All free. Total setup ≈ 30 minutes.
