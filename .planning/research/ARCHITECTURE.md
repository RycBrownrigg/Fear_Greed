# Architecture Research

**Domain:** Self-hosted market sentiment index (ingest, compute, serve) over free U.S. market data
**Researched:** 2026-12-16
**Confidence:** MEDIUM-HIGH. Source behaviour and calendar facts marked "verified" below were probed on 2026-12-16. The component design is engineering judgement, not an external standard.

## Standard Architecture

Use a **modular monolith**: one Python process, one SQLite file, and a pure scoring core with no I/O and no clock. Data flows one way: sources → store → engine → store → API → consumers. The API never fetches or computes.

### System Overview

```
 Yahoo        Cboe         FRED        Constituent list        CNN (optional)
   │            │            │                │                      │
┌──┴────────────┴────────────┴────────────────┴──────────┐     ┌─────┴──────┐
│ SOURCES  one adapter per provider: fetch, parse, check │     │ comparison │
└───────────────────────────┬────────────────────────────┘     │ fetcher    │
                            ▼                                  └─────┬──────┘
┌────────────────┐   ┌──────────────┐   ┌───────────────┐            │
│ MARKET CALENDAR│──►│ JOBS         │──►│ INGEST        │            │
│ phase, session │   │ tick, sweep, │   │ upsert, cover-│            │
└───────┬────────┘   │ backfill     │   │ age, fallback │            │
        │            └──────┬───────┘   └──────┬────────┘            │
        │                   │                  ▼                     ▼
        │                   │      ┌──────────────────────────────────────┐
        │                   │      │ STORE (SQLite, WAL)                  │
        │                   │      │ raw inputs │ readings │ cnn │ status │
        │                   │      └──────┬───────────▲────────────┬──────┘
        │                   ▼             ▼ as-of view│ publish    │
        │            ┌────────────────────────────────┴───┐        │
        └───────────►│ ENGINE  evaluate(session, known_at)│        │
                     │   └─ pure core: indicators →       │        │
                     │      normalise → composite → zone  │        │
                     └────────────────────────────────────┘        │
                                                                   ▼
                                  ┌──────────────────────────────────────┐
                                  │ API (FastAPI, read-only)             │
                                  └───────┬───────────────────┬──────────┘
                                          ▼                   ▼
                                   other programs         dashboard
```

### Component Responsibilities

| Component | Owns | Must not | Communicates with |
|-----------|------|----------|-------------------|
| `calendar` | Sessions, holidays, early closes, market phase | Fetch data | Jobs, engine, API (freshness) |
| `sources/*` | HTTP, headers, throttling, retries, parsing into typed records | Write to the DB, score | External providers; returns records to ingest |
| `ingest` | Validation, upsert, fallback choice, coverage, source health | Know how scoring works | Sources, store |
| `store` | Schema, queries, atomic publish | Business rules | Everyone except sources and core |
| `core` (pure) | Raw indicator series, normalisation, directionality, composite, zones | I/O, `now()`, config globals | Called only by the engine |
| `engine` | Builds the as-of view, calls core, assembles a reading with metadata | Fetch data | Calendar, store, core |
| `jobs` | Deciding what is due, ordering ingest then evaluate | Contain scoring logic | Calendar, ingest, engine |
| `api` | Schemas, auth, freshness labels, CSV/JSON export | Call sources or the engine | Store (read), calendar |
| `web` | Display | Read the DB directly | API only |
| `compare` | CNN values and gap reports | Feed values into scoring | Store |

### Data Model (the contract between components)

| Table | Key | Notes |
|-------|-----|-------|
| `daily_bar` | symbol, session | open, high, low, close, adj_close, volume, source, fetched_at. Completed sessions only |
| `live_quote` | symbol | Latest partial-day values, overwritten. Kept apart so half-formed bars never enter history |
| `series_obs` | series_id, session | Put/call, HY OAS, IG OAS. value, source, fetched_at, available_at |
| `membership` | symbol, valid_from | valid_to nullable, for point-in-time S&P 500 membership |
| `daily_reading` | session, method_version | score, zone, status, final flag, computed_at. One row per session, upserted |
| `live_reading` | as_of | Intraday snapshots, prunable |
| `component_score` | reading, indicator | raw_value, score, data_date, stale, source, coverage, inputs JSON |
| `source_status` | source | last success, last error, consecutive failures |
| `cnn_value` | session, indicator | For comparison only |

`method_version` is a hash of the scoring config (normalisation type, window, boundary rule). Tuning creates a new version by re-scoring stored raw data with no re-download, and history never silently mixes methods.

## Recommended Project Structure

```
src/feargreed/
├── config.py          # settings; keys from env only
├── calendar.py        # thin wrapper over exchange_calendars
├── sources/           # base.py, yahoo.py, cboe.py, fred.py, constituents.py, cnn.py
├── core/              # PURE: views.py, indicators/, normalize.py, composite.py
├── store/             # schema.sql, db.py, repos.py
├── ingest.py          # sources → store
├── engine.py          # store → core → store
├── jobs.py            # tick, constituent sweep, finalise, backfill
├── api/               # app.py, routes, schemas
├── web/               # static dashboard
└── cli.py             # backfill, rescore, compare, doctor
tests/
├── fixtures/          # recorded provider responses; tests never hit the network
└── test_no_lookahead.py
```

### Structure Rationale

- **`core/` is import-isolated** (no `httpx`, `sqlite3`, `datetime.now`). This is what makes backfill and live provably the same code. Enforce with an import-lint test.
- **`sources/` is one file per provider** because providers break independently.
- **No `services/` or message queue layer.** There is one process, one writer and about seven indicators.

## Architectural Patterns

### Pattern 1: One evaluation function, parameterised by two times

**What:** `evaluate(session, known_at, method)`. `session` is the trading date being scored. `known_at` limits which records are visible. Live passes `(today, now)`. EOD passes `(D, now)`. Backfill passes `(D, final_time(D))`. There is no `is_backfill` branch inside.

**Rules that prevent look-ahead:**
1. The view returns only observations with `session <= D` **and** `available_at <= known_at`.
2. Normalisation windows are trailing only: raw values for the W sessions ending at D. No full-sample mean, percentile, `bfill` or centred rolling.
3. Live readings compare today's provisional raw value against **finalised** prior sessions, never against earlier intraday samples.
4. Breadth uses members as of each session, not today's list.
5. `available_at` for historical rows cannot come from `fetched_at` (which is today). Synthesise it from a per-source publication rule.

**Convention to decide and document:** the daily reading for D uses observations *dated* D, even though some are published on D+1. History then equals the final live value. A consumer treating history as a trading signal must know D was only fully known on D+1.

```python
def evaluate(session: date, known_at: datetime, method: Method, repo) -> Reading:
    view = repo.view(session=session, known_at=known_at)   # the only data access
    components = []
    for ind in INDICATORS:
        raw = ind.raw_series(view)                         # pure, ends at or before `session`
        score = normalise(raw.tail(method.window), higher_is_greed=ind.higher_is_greed)
        components.append(Component(ind.id, score, raw.iloc[-1], data_date=raw.index[-1]))
    return composite(components, session, method)          # applies staleness and min-count
```

**Two tests to require:**
- *Truncation invariance:* `evaluate(D)` on a DB truncated after D equals `evaluate(D)` on the full DB.
- *Replay parity:* the live path fed recorded fixtures for D gives the same numbers as backfill for D.

**History depth** each source must cover is `indicator lookback + W + backfill length`:

| Indicator | Lookback (sessions) | W=252, 1-year backfill | W=504, 1-year backfill |
|-----------|--------------------|------------------------|------------------------|
| Strength (52-week) | 252 | 756 | 1008 |
| Momentum | 125 | 629 | 881 |
| VIX, safe haven | 50, 20 | about 560 | about 810 |
| Junk spread (FRED) | 0 | 504 | 756 |

Yahoo offers a `5y` range (verified, 1254 daily rows), which covers every case. **FRED's ICE BofA series hold only 3 years** (verified: CSV starts 2023-12-18, about 750 sessions), so W=504 is at the limit for junk demand. Start storing FRED early so the local copy grows beyond the rolling window.

### Pattern 2: Calendar-driven state machine with one reconciling tick

**What:** a single job runs every minute, asks the calendar for the phase, looks at the DB, and does whatever is missing. This replaces many cron entries and handles holidays, half days, restarts and missed runs in one place.

Use `exchange_calendars` (4.13.4, 2026-11-29). Verified locally: XNYS gives 13:00 ET closes on 2026-11-27 and 2026-12-24, and includes the unplanned closure of 2025-01-09. The example below was run against it.

```python
SETTLE = pd.Timedelta(minutes=20)          # lets closing prices settle (VIX ends 16:15)
cal = xcals.get_calendar("XNYS")

def market_phase(now):                     # tz-aware Timestamp
    day = now.tz_convert("America/New_York").strftime("%Y-%m-%d")
    if cal.is_session(day):
        opens, closes = cal.session_open(day), cal.session_close(day)
        if opens <= now < closes:
            return "open", day
        if closes <= now < closes + SETTLE:
            return "settling", day
        if now >= closes + SETTLE:
            return "closed", day
        prev = cal.previous_session(day)   # pre-market
    else:
        prev = cal.date_to_session(day, direction="previous")
    return "closed", prev.strftime("%Y-%m-%d")
```

| Phase | Tick does | API reports |
|-------|-----------|-------------|
| open | Refresh fast-tier quotes, evaluate, append `live_reading` | `mode: live` |
| settling | Nothing new | Last live reading |
| closed | Ensure the last N sessions have complete daily bars and readings; re-evaluate any not yet final | `mode: eod`, with `final` true or false |

**Caveats:**
- The calendar's default upper bound is one year ahead (verified: 2027-12-16). Rebuild the object daily, or a service that runs for over a year will fail.
- The calendar is a plan, not proof. If the phase is open but the index quote timestamp is old, do not label the reading live. This covers unscheduled halts and a stale library.
- Store UTC; define `session` as the New York date. Never use the server's local date.

**Finalisation timeline for session D (ET):**

| Time | Event | Reading for D |
|------|-------|---------------|
| close + 20 min | Daily bars fetched | provisional EOD |
| evening, about 21:30-22:30 | Cboe put/call file appears (file timestamps, 3 samples) | provisional, updated |
| D+1, about 10:30 | FRED OAS for D appears (FRED showed 9:27 CT) | final |

Re-evaluating the last 5 sessions on every closed-phase pass is idempotent and self-healing. **Catch-up after downtime, EOD and backfill are then the same operation** over different date ranges.

### Pattern 3: Daily-only indicators as as-of values, not special cases

**What:** every component carries `data_date`. The view's "latest value visible at `known_at`" gives carry-forward with no extra code. Each series declares its expected publication lag, and staleness is measured in sessions beyond that lag.

| Series | Intraday value during D | Normal lag | Source (verified 2026-12-16) |
|--------|------------------------|------------|------------------------------|
| Equity put/call | D-1 | 1 session | Cboe daily JSON `cdn.cboe.com/data/us/options/market_statistics/daily/YYYY-MM-DD_daily_options`, from 2019-10-07; 403 on non-trading days and before publication |
| HY and IG OAS | D-2 until about 10:30 ET, then D-1 | 1-2 sessions | FRED `fredgraph.csv?id=BAMLH0A0HYM2` and `BAMLC0A0CM`, no key needed |

- Expected lag is **not** stale. Beyond the limit (suggest 3 extra sessions), drop the component and mark the reading incomplete.
- Below a minimum component count (suggest 5 of 7), do not publish a new composite; keep serving the last one with its age. This protects the core value.
- A fallback source is a **separate series with its own history**. Never splice an HYG/LQD proxy into the FRED spread window; score the proxy against proxy history.
- Cboe CSV history (2006-11-01 to 2019-10-04) and the later JSON reportedly use different aggregation definitions (single unofficial source), so do not let one window straddle them.

This resolves the open put/call question for this backfill: one request per session, about 750 requests for three years, stored once. Cboe's terms of use for this have not been reviewed.

### Pattern 4: Two refresh tiers for breadth over ~500 stocks

**Compute is not the problem.** A full recompute of rolling 252-day highs/lows plus the McClellan summation over 1260 × 503 synthetic data took 43 ms on an M1 Max with about 10 MB of input. Expect a few hundred ms at worst on 1 vCPU. **Recompute the whole series each time; do not build incremental EMA or rolling-max state**, which drifts after restarts and splits live from backfill.

**Network is the problem.** Verified options:

| Method | Requests per sweep | Gives | Limit |
|--------|-------------------|-------|-------|
| Chart endpoint, `range=1d`, per symbol | 503 (about 1.3 KB each) | price, day high/low, volume | 39k requests/day at 5 min, 196k at 1 min |
| Spark endpoint, batched | 26 | price only, **no volume** | max 20 symbols per request |
| Quote endpoint | few | richer | returned 401 without a session crumb |

**Recommendation:**
- **Fast tier** (every 1-5 min): the handful of index and ETF symbols (`^GSPC`, `^VIX`, `TLT`, and `HYG`/`LQD` if used).
- **Slow tier** (default every 15 min, configurable): throttled constituent sweep at about 2-5 requests/s, so 2-4 minutes per sweep. Write the breadth inputs atomically when the sweep ends; the composite reuses the latest completed sweep and reports its `data_date` and time.
- **Circuit breaker:** on 429 or repeated failure, stop sweeping, hold breadth at last EOD, flag it.
- Use **ratio-adjusted** McClellan, `(up_vol - down_vol) / (up_vol + down_vol)`, so partial-day volume does not distort the intraday value.
- Seed the summation from a fixed anchor date stored in config, so its level does not jump when the fetch window moves.
- Compute strength as `(new highs - new lows) / eligible members`, and require a minimum coverage (suggest 95%).

Safe yfinance or Yahoo request rates are undocumented (LOW confidence); measure from the VPS. Yahoo's split and dividend adjustments also rewrite history, so re-fetch the full range for a symbol when the overlap with stored values disagrees. Use adjusted close for TLT and safe-haven returns.

## Data Flow

### Request Flow

```
Client GET /api/v1/current
    ↓
API → read latest published reading → join components
    ↓
calendar phase → label mode (live/eod), age, final, stale components
    ↓
JSON   (no network calls, no scoring, so latency and uptime do not depend on providers)
```

### State Management

All durable state is in SQLite. The process holds only caches that can be rebuilt. Jobs derive what is due from the DB, so no persistent job store is needed.

### Key Data Flows

1. **Live tick:** calendar says open → fast quotes into `live_quote` → `evaluate(today, now)` → one transaction writes `live_reading` + components.
2. **Constituent sweep:** throttled fetch → `live_quote` for 503 symbols → picked up by the next tick.
3. **EOD/finalise:** completed bars into `daily_bar`, series into `series_obs` → `evaluate(D, now)` for recent sessions → upsert `daily_reading`.
4. **Backfill (CLI):** bulk ingest of full ranges once → loop `evaluate(D, final_time(D))` oldest to newest with no network access → upsert.
5. **Rescore (tuning):** flow 4 without the ingest, under a new `method_version`.
6. **Comparison:** CNN values → `cnn_value` → gap report → a human changes config → flow 5. No automatic feedback into scores. Tune on one period and check the gap on a held-out one.

## Scaling Considerations

User count is not a meaningful axis here (one owner, a few client programs).

| Scale | Architecture Adjustments |
|-------|--------------------------|
| A few clients polling each minute | The monolith as described |
| Frequent history or export calls | Index on `(method_version, session)`; cache the history response until the next publish |
| Many consumers | Put a reverse proxy cache in front; still no service split |

### Scaling Priorities

1. **First bottleneck:** provider rate limits and blocks. Fix with slower breadth cadence, throttling and the circuit breaker.
2. **Second bottleneck:** write contention if the backfill CLI runs beside the service. WAL lets readers proceed alongside one writer; set `busy_timeout` and keep transactions short (never hold one across an HTTP call).
3. **Third:** memory on 1 GB if several full panels are copied. Load only needed columns.

## Anti-Patterns

### Anti-Pattern 1: A separate backfill script
**What people do:** write vectorised one-off code for history and different incremental code for live.
**Why it's wrong:** the two disagree, and look-ahead hides in the vectorised one.
**Do this instead:** one `evaluate`, looped. At about 250 sessions, speed does not matter. Caching raw series per run is fine if the truncation test still passes.

### Anti-Pattern 2: Fetching inside the API request
**What people do:** compute on demand when `/current` is called.
**Why it's wrong:** slow, fails when Yahoo does, and multiplies requests per client.
**Do this instead:** serve the last published reading with its age.

### Anti-Pattern 3: Writing today's partial bar into daily history
**What people do:** upsert whatever the chart endpoint returns.
**Why it's wrong:** a mid-session price becomes a permanent "close" and pollutes windows and 52-week extremes.
**Do this instead:** `live_quote` until `close + SETTLE`.

### Anti-Pattern 4: Scheduler inside multiple web workers
**What people do:** run Uvicorn with several workers and start the scheduler at app startup.
**Why it's wrong:** every worker ingests, multiplying requests and writers.
**Do this instead:** one worker, scheduler started in the FastAPI lifespan, blocking work in a thread, `max_instances=1` and `coalesce=True`. If using APScheduler, pin `<4` (3.11.3 is stable; 4.0 is still alpha). A plain asyncio tick loop is also sufficient.

### Anti-Pattern 5: Coverage and staleness as silent defaults
**What people do:** drop missing stocks or forward-fill forever.
**Why it's wrong:** the score looks healthy while inputs are dead.
**Do this instead:** store coverage, `data_date` and `stale` per component and show them in the API and `/health`.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Yahoo chart/spark | Throttled HTTP client, one adapter | Unofficial; terms restrict automated use. Running intraday bar not observed live (market was closed) |
| Cboe daily JSON | One file per session, fetch once | 403 means non-trading day **or not yet published**; retry, do not record as holiday |
| FRED CSV | Daily fetch | 3-year rolling window; never delete local rows the source has dropped |
| Constituent list (e.g. Wikipedia) | Weekly refresh, diff into `membership` | Reject a refresh with an implausible count. Delisted names may have no Yahoo history, a residual survivorship bias to document |
| CNN graphdata | Optional daily job | Returned HTTP 418 "You're a bot" to a plain request. Must never affect the service if it fails |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| sources → ingest | Typed records returned | Sources are testable with fixtures |
| engine → core | DataFrames in, values out | No I/O in core |
| jobs ↔ API | Only through the store | Either can fail without taking down the other |
| web → API | HTTP | Keeps the API complete for other programs |

## Suggested Build Order

Dependencies: calendar + store → sources → engine → backfill → live → dashboard → tuning. The API comes early because it is the core value.

| # | Slice | Contains | Why here |
|---|-------|----------|----------|
| 1 | Walking skeleton | Calendar, schema, Yahoo adapter, **one** indicator (VIX), `evaluate(session, known_at)`, `/current` and `/health` | Fixes the boundaries and the as-of view before there is code to retrofit. Deploy to the VPS now to learn whether providers block its IP |
| 2 | History on one code path | Backfill CLI, momentum and safe haven, normalisation, `method_version`, `/history`, `/components`, look-ahead tests | Cheap indicators prove the engine before the hard data |
| 3 | Daily-only sources | Cboe put/call, FRED spreads, `data_date`, staleness rules | FRED's window is rolling, so start collecting early |
| 4 | Breadth | Membership, bulk EOD download, strength, McClellan, coverage | Largest and riskiest data work; EOD only first. All seven then exist and the composite is complete |
| 5 | Live operation | Tick job, finalisation, two-tier sweep, circuit breaker, reboot and catch-up | Needs all indicators working at EOD. Must be verified during market hours and across a half day or holiday |
| 6 | Dashboard and export | Static UI, comparisons, CSV/JSON, methodology page, optional auth | Pure API consumer |
| 7 | CNN comparison and tuning | Comparison fetcher, gap report, rescore | Needs full history. Consider recording CNN values from slice 3 |

**Research flags:** slice 4 (point-in-time membership source, bulk download limits) and slice 5 (intraday Yahoo behaviour and safe cadence from the VPS) need deeper research or a spike. Slices 1, 2 and 6 are standard.

**Decide before slice 2:** normalisation type and window (FRED depth limits W=504), the D+1 history convention, the minimum component count, and zone boundaries for decimals.

## Sources

Probed or executed on 2026-12-16 (HIGH for what was observed):
- `exchange_calendars` 4.13.4, run locally; [PyPI metadata](https://pypi.org/pypi/exchange-calendars/json)
- [FRED BAMLH0A0HYM2](https://fred.stlouisfed.org/series/BAMLH0A0HYM2), 3-year limit note, plus CSV download of both OAS series
- [Cboe historical data page](https://www.cboe.com/us/options/market_statistics/historical_data/), [equity CSV](https://cdn.cboe.com/resources/options/volume_and_call_put_ratios/equitypc.csv), and daily JSON requests and headers
- Yahoo chart, spark and quote endpoints, direct requests
- CNN graphdata endpoint, direct request
- Local breadth benchmark on synthetic data

Secondary (MEDIUM or LOW):
- [APScheduler on PyPI](https://pypi.org/pypi/APScheduler/json)
- [SQLite WAL documentation](https://www.sqlite.org/wal.html), via search summary
- [StockCharts McClellan Summation Index](https://chartschool.stockcharts.com/table-of-contents/market-indicators/mcclellan-summation-index)
- [yfinance rate-limit discussion](https://github.com/ranaroussi/yfinance/discussions/2431)
- [almanac PR on Cboe definition change](https://github.com/mortalbeing1987-ux/almanac/pull/12), single unofficial source
- [hanshof/sp500_constituents](https://github.com/hanshof/sp500_constituents) and [index-constitution](https://pypi.org/project/index-constitution/), not validated

---
*Architecture research for: self-hosted Fear & Greed style sentiment index*
*Researched: 2026-12-16*
