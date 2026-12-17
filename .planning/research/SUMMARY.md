# Project Research Summary

**Project:** Fear & Greed Index (self-hosted, API-first, one owner)
**Domain:** Self-hosted market sentiment index: data ingestion, indicator computation, JSON API, light dashboard, on a 1-2 vCPU / 1-2 GB Ubuntu VPS
**Researched:** 2026-12-16
**Confidence:** MEDIUM overall (HIGH for versions, source behaviour and calendar facts observed directly; MEDIUM for operational reliability; LOW for external terms, which were not verified and need the owner)

## Executive Summary

This is a small, single-process market sentiment service. It computes a seven-indicator, equal-weighted composite score (0-100) from free U.S. market data, stores raw inputs and daily readings in SQLite, and serves them through a read-only FastAPI JSON API with a static dashboard. Experts build this shape as a modular monolith with one scheduler, one writer and a pure scoring core. The architecture researchers recommend exactly that: one evaluation function, parameterised by session date and "known at" time, used by live, end-of-day and backfill alike, so look-ahead bias cannot hide in a separate backfill script.

The recommended stack is Python 3.14, uv, FastAPI and Uvicorn (one worker), APScheduler 3.x in process, stdlib `sqlite3` in WAL mode, pandas for indicator maths, `exchange_calendars` (XNYS) for market phase, and yfinance for Yahoo prices. Cboe publishes a daily JSON file with the equity put/call ratio from 2019-10-07, which closes the put/call history gap. FRED supplies high-yield and investment-grade OAS, but only as a rolling three-year window. The API must never fetch upstream during a request; it serves the last published reading with its age and freshness flags.

The main risk is not technical. Three sources the design depends on (Yahoo, Cboe, FRED) carry terms that restrict automated collection, storage and onward serving, and the CNN comparison is of uncertain terms standing. These are owner decisions that must be made before the data layer is built, not after. The second cluster of risks is methodological and easy to get wrong silently: look-ahead in backfill, McClellan summation drift, adjusted-versus-raw prices, survivorship bias in the S&P 500 universe, and treating a partly-prior-day reading as live. Each has a concrete prevention in the findings below, and most can be enforced with tests (truncation invariance, start-date invariance, split and holiday fixtures).

## Owner decisions required (open, prominent)

These are not resolved by research. Each affects a phase and should be recorded in PROJECT.md before the data layer is built.

1. **Yahoo terms (blocks the price feed).** Yahoo's terms prohibit automated collection "using any automated means" without express permission, and restrict high-volume activity and databases that substitute for the service. Every price input depends on yfinance against this clause. Verification limit: the terms page was read (first 100,000 characters) and this is not legal advice. The owner must accept or reject this risk, or the price adapter must be designed to be replaced.
2. **FRED storage clause (conflicts with "store raw inputs").** FRED prohibits storing, caching or archiving FRED content, and the ICE series notes bar furnishing the data to third parties. Stack research recommends a per-source `persist_raw` flag, defaulting to off for FRED: re-fetch the three-year window into memory and persist only derived scores. Architecture and pitfalls research recommend archiving FRED now, because the window rolls forward daily. These two positions conflict directly; see Disagreements below. Verification limit: the terms were read from FRED pages; ICE restrictions are quoted from series notes, not a licence.
3. **Cboe terms (put/call history).** Cboe allows one copy for personal non-commercial use and prohibits storing in a retrieval system and creating derivative works such as an index. The JSON path is undocumented and can change without notice. Verification limit: the terms page was read; the JSON endpoint's permission status was not reviewed.
4. **CNN comparison (terms not verified).** CNN returned HTTP 451 to the research fetch tool, and its data endpoint returned HTTP 418 to a plain client. Older CNN terms bar robots, extraction tools and database construction. Research recommends: treat automated CNN access as not permitted until the owner reads the current terms in a browser; make comparison a CSV import (the mandatory path); keep any automated fetch optional, off by default and out of the live calculation. Never serve CNN values or use them as fallback.
5. **Redistribution and exposure.** The service should stay private (localhost bind, optional API key). Raw licensed values (FRED OAS, Cboe put/call) should be withheld from any public or redistributed surface, with raw values separated from scores in API serialisation.
6. **Zone boundaries and CNN label edges.** Half-open intervals on the one-decimal score are recommended (see Zone boundaries). The PRD's integer ranges differ at 55 and 75. The owner must confirm.

## Key Findings

### Recommended Stack

Python 3.14.x with uv 0.13.x for install, venv and lockfile; FastAPI 0.168.x with Uvicorn 0.58.x as a single worker; APScheduler 3.11.3 with `BackgroundScheduler` (4.0 is alpha, do not use); stdlib `sqlite3` in WAL mode; pandas 3.1.x and NumPy 2.5.x; pydantic-settings for env-based config (`SecretStr` for keys); exchange-calendars 4.13.x for NYSE sessions; yfinance 1.8.0 for Yahoo prices (it handles cookie/crumb and browser impersonation, which should not be rewritten); httpx2 (not `httpx`) for other HTTP; tenacity for retries; Jinja2 and vendored uPlot for the dashboard; systemd for supervision. Development tools: ruff, mypy, pytest with recorded fixtures (no live calls in tests), time-machine for holiday and DST tests.

Memory: a rough measurement on macOS arm64 peaked at about 156 MB RSS with five 1260x503 frames. A 1 GB VPS is enough, but the nightly full download is the memory peak; add a swap file and `MemoryMax=` on the unit as a safeguard.

Avoid: Stooq CSV (now returns a proof-of-work page), `equitypc.csv` as the live put/call source (ends 2019-10-04), `cdn.cboe.com/api/global/delayed_quotes` (Cloudflare 403), hand-written Yahoo scraping, multiple workers, Celery/Redis, Postgres, Airflow, and SPA frameworks.

### Data Sources (verified where marked)

| Input | Primary | Fallback | History and freshness |
|-------|---------|----------|------------------------|
| S&P 500 index (`^GSPC`) | yfinance | Carry forward, mark stale | Ten years returned (2512 rows). Intraday latency not verified |
| VIX (`^VIX`) | yfinance | Cboe `VIX_History.csv` (from 1990) | Stamped at a different time from stocks; join on NY session date |
| `TLT`, `HYG`, `LQD` | yfinance | Alpaca (optional) | Adjusted close for return-based scores |
| S&P 500 stocks | yfinance, throttled | Alpaca (optional) | Tiered refresh (see Pattern below) |
| Equity put/call | Cboe daily JSON, one file per session | Carry forward, mark stale (no second free source found) | From 2019-10-07; value under `EQUITY PUT/CALL RATIO`; a weekend, holiday or unpublished date returns HTTP 403 |
| HY and IG OAS | FRED (`BAMLH0A0HYM2`, `BAMLC0A0CM`) | `HYG`/`LQD` price ratio, scored as its own series | Only three years (from 2023-12-18); published the morning after (about 09:27 CT observed) |
| S&P 500 constituents | `datasets/s-and-p-500-companies` CSV | SPY holdings xlsx, then committed snapshot | 503 symbols on 2026-12-16; SPY cross-check matched |

Key facts: Yahoo `BRK.B` must map to `BRK-B`. Re-download the full adjusted window nightly rather than appending. Put/call should be computed from call and put volume for precision (2026-12-15: 0.6577, published 0.66). A missing put/call value must never be read as zero; validate a plausible range (about 0.2 to 2.0).

### Expected Features

**Must have (table stakes):**
- Current reading API with score, zone (machine key and label), as-of, live/EOD mode, and `stale` flag; numbers as numbers
- Comparisons: previous close, one week, one month, one year (trading-day lookbacks; return the date actually used, `null` if no history)
- History endpoint with `from`, `to`, `limit`, ascending, one row per trading day, and `?format=csv`
- Components endpoint: raw value, units, direction, score, as-of, source, status (`ok`, `carried_forward`, `missing`)
- Health endpoint: last successful refresh, per-source status, age of newest reading; distinguishes process alive from data fresh
- Freshness and completeness flags; `components_available` out of seven
- Stable, versioned contract (`/api/v1`, OpenAPI, UTC ISO 8601, additive changes only)
- Last-good serving: API reads only the database; 503 only when no reading exists
- Trading calendar from a maintained library (holidays, early closes, time zone)
- Backfill of at least one year, with no look-ahead
- Methodology page and disclaimer (independent calculation, not CNN)
- Dashboard: score, zone, live/EOD, comparisons, history chart with zone bands and range selector, component panel
- Safe defaults: localhost bind, optional static API key, no secrets in code

**Should have (differentiators):**
- Methodology version on every stored score, built into the first schema (hard to add later)
- Recompute from stored raw inputs (one CLI command; scoring is a pure function of stored inputs)
- Explain fields per component (window, mean, deviation or percentile)
- `backfilled` vs `live_recorded` flag; backfill uses today's membership and is marked as biased
- CNN comparison report from an imported CSV (CLI report, not a public endpoint)
- Fallback sources visible per reading (a proxy switch changes the meaning of the score)
- ETag and Cache-Control headers (cheap; can be v1)

**Defer (v2+ or v1.x):**
- Webhook zone alerts (de-duplicate and add hysteresis; recommended out of v1)
- S&P 500 overlay and per-component history charts (after daily use)
- Opt-in daily CNN fetch script (only if manual entry is too sparse and the owner accepts the terms risk)
- NYSE-wide breadth from a better source (only if comparison shows it causes the gap)
- Prometheus metrics, zone statistics

**Anti-features (do not build):** websocket or streaming, trading signals or backtests, fitted weights or ML to match CNN, CNN as fallback or blended input, returning CNN values anywhere public, intraday history endpoint, user accounts or billing, email alerts via SMTP, SPA build step, configurable per-request weights.

### Architecture Approach

A modular monolith: one Python process, one SQLite file, a pure `core/` package (no I/O, no clock, no config globals, enforced by an import-lint test), and a single `evaluate(session, known_at, method)` function. Data flows one way: sources, then ingest, then store, then engine, then store, then API, then consumers. The API and web layer never call sources or the engine.

**Major components:**
1. `calendar` — sessions, holidays, early closes, market phase (open, settling, closed); wraps `exchange_calendars`; rebuild daily because the default upper bound is one year ahead of process start
2. `sources/*` — one adapter per provider: HTTP, headers, throttling, retries, parsing into typed records; testable with fixtures
3. `ingest` — validation, upsert, fallback choice, coverage, source health; knows nothing about scoring
4. `store` — schema, queries, atomic publish; tables for `daily_bar`, `live_quote`, `series_obs` (with `available_at`), `membership`, `daily_reading`, `live_reading`, `component_score`, `source_status`, `cnn_value`
5. `core` (pure) — indicators, normalisation, directionality, composite, zones
6. `engine` — builds the as-of view, calls core, assembles a reading with metadata
7. `jobs` — decides what is due (one reconciling tick per minute), ordering ingest then evaluate
8. `api` and `web` — read-only; `compare` writes only to a private table used by the report

**Key patterns:**
- One evaluation function parameterised by two times. Rules: the view returns only observations with `session <= D` and `available_at <= known_at`; normalisation windows are trailing only; live compares today's provisional value against finalised prior sessions; breadth uses members as of each session; `available_at` for history comes from a publication rule, never `fetched_at`. Two tests are required: truncation invariance and replay parity between live and backfill.
- A single reconciling tick replaces many cron entries. Phase: open (refresh fast tier, evaluate, append live reading), settling (16:00-16:20 ET, nothing new), closed (re-evaluate the last N sessions so the process is idempotent and self-healing).
- Finalisation timeline for session D: bars at close plus about 20 minutes (provisional EOD), put/call the same evening or about 21:30-22:30 ET (provisional, updated), FRED at about 10:30 ET on D+1 (final).
- Daily-only series are as-of values, not special cases: every component carries `data_date`; staleness is measured in sessions beyond the expected publication lag.
- Two refresh tiers for breadth (see Disagreements; the cadence is not settled). Recompute the whole breadth series each time rather than maintaining incremental EMA or rolling-max state.
- Ratio-adjusted McClellan `(up - down) / (up + down)`, seeded from a fixed anchor date stored in config. Strength computed as `(new highs - new lows) / eligible members`, with a minimum coverage (suggested 95%).

### Critical Pitfalls

1. **Treating "free to download" as "allowed to use"** — see Owner decisions. Prevention: per-source terms record accepted by the owner; adapter with an enable flag per source; raw values separated from scores; no spoofed headers or proxy rotation to get past blocks; a block is a signal to stop or change source.
2. **Yahoo as a stable API** — 429 and empty frames get read as "no data" or "delisted". Prevention: one adapter, a shared rate limiter, jittered backoff, a circuit breaker; classify outcomes (ok, rate-limited, blocked, not found, empty, schema changed); never turn an error into an empty series; require about 98% constituent coverage before publishing breadth; set `yf.set_tz_cache_location()` to a writable state directory.
3. **Stale data shown as live** — the API returns 200 with fresh timestamps while inputs are days old (observed: at 19:23 ET, `^GSPC` 1-minute bars existed but daily bar was null). Prevention: store `observed_at` separately from `fetched_at`; per-component `as_of`, `source`, `status`; composite status is the worst component; cap carry-forward; `/health` fails on data age.
4. **FRED history loss and lag** — three-year rolling window (observed about 756 observations, exactly a 504-day window plus 252-day backfill with no margin). Prevention: start storing immediately and append only; upsert, never overwrite with the shorter window; apply the one-day publication lag in backfill; never splice the HYG/LQD proxy into OAS.
5. **Under-estimating history depth** — required depth is output days plus window plus lookback, about 756 sessions with W=252 and about 1,008 with W=504. Prevention: compute required depth from config, fetch with margin, emit no score below a minimum observation count. The two-year Yahoo figure in the original PROJECT.md is insufficient; Yahoo returned ten years, so depth is not a Yahoo constraint, only FRED's is.
6. **Look-ahead in backfill and survivorship bias** — full-sample ranking moved momentum by 8.5 points on average (observed). Prevention: one scoring function for backfill and live; truncation test; label backfilled rows; store `universe_version`; snapshot membership daily from launch; express highs and breadth as ratios of counted names; exclude names with fewer than 252 bars from the 52-week count.
7. **Adjusted versus raw prices** — the stored series changes on every dividend or split; TLT adjusted and raw differed by 17% five years ago (observed); raw TLT moved the safe-haven score by 0.6 points on average. Prevention: state the rule per indicator; refetch full windows nightly; store raw close, adjusted close and events; split-day test.
8. **McClellan Summation depends on the start date** — observed: cumulative sums from four start dates ended between -3480 and -1683, while the closed form gave 311.49 for all four. Prevention: compute the closed form `summation(t) = 19 * EMA5%(t) - 9 * EMA10%(t) + C` (neutral C) with no accumulation; warm up 150 sessions; start-date invariance test; normalise against its own trailing history. It will not match published NYSE `$NYSI` levels.
9. **Assuming the close is final at 16:00 ET** — `^VIX` updates until about 16:15; FRED arrives next morning; put/call was 403 at 19:23 ET for the current date (publication time not yet measured). Prevention: states `intraday`, `eod_preliminary`, `eod_final`; finalisation job next morning with deadline; upsert by session date.
10. **Calendar, holidays and early closes** — hardcoded weekday rules fail. Prevention: XNYS calendar in `America/New_York`; test 2025-01-09 (unscheduled closure), 2026-12-24 (13:00 close), 2026-12-25 (closed); filter every series to sessions before rolling; comparisons use the nearest session on or before the target date.
11. **Normalisation choice (z-score vs percentile)** — they are not interchangeable: 7-17 point differences in mean and max on the same data (observed); window length alone moved momentum up to 18 points. Prevention: make method, window and clip explicit configuration, stored with each score; choose by per-component comparison against CNN; test each indicator with a known greed and fear case (the PRD's "invert" wording invites double inversion).
12. **Tuning to CNN as if it should match** — CNN does not publish its scaling and this project uses S&P 500 breadth, not NYSE. Prevention: set tolerance before tuning (suggested composite MAE of 10 points or less and correlation of 0.8 or more, judgement not sourced, confirm after first comparison); report the structural gap; never make CNN a runtime dependency.

## Implications for Roadmap

Research supports a seven-slice build. The four reports propose different groupings and orders; they are reconciled below. Suggested phases follow the architecture build order, with the PITFALLS phase labels (P1-P7) mapped in for traceability.

### Phase 1: Source feasibility, terms decisions, and walking skeleton
**Rationale:** Owner decisions on terms, the Yahoo IP-block spike and the put/call and FRED archive all block later work, and the as-of view and boundaries are cheapest to fix before code exists. (Architecture slice 1; PITFALLS P1.)
**Delivers:** Calendar wrapper with phase logic; SQLite schema with `available_at` and `method_version`; Yahoo adapter for `^GSPC` and `^VIX` with a fixture; `evaluate(session, known_at)` for one indicator (VIX); `/current` and `/health` with freshness flags; per-source terms record signed off by the owner; deployment to the VPS to learn whether the IP is blocked.
**Addresses:** Current reading API, freshness flags, health, last-good serving, trading calendar, safe defaults.
**Avoids:** Terms of use (Pitfall 1), stale-as-live (3), EOD finality as states (9), calendar (10).

### Phase 2: History on one code path
**Rationale:** Cheap indicators prove the engine and the no-look-ahead tests before the expensive data work. (Architecture slice 2; PITFALLS P2-P3.)
**Delivers:** Backfill CLI; momentum and safe-haven indicators; trailing normalisation with explicit method and window; `method_version`; `/history` and `/components`; truncation invariance and replay parity tests; split and holiday fixtures.
**Uses:** pandas, exchange-calendars, time-machine, pytest with recorded fixtures.
**Addresses:** Backfill of at least one year, methodology version, recompute, history and CSV export, components API.
**Avoids:** Look-ahead (11), adjusted prices (7), history depth (5), normalisation choice (12).

### Phase 3: Daily-only sources
**Rationale:** FRED's window rolls forward daily, so the archive must start early. Put/call and OAS need the as-of and lag logic that Phase 2 establishes. (Architecture slice 3; PITFALLS P1 for FRED archive.)
**Delivers:** Cboe put/call adapter (one file per session, 403 interpreted through the calendar, plausibility range check); FRED adapter (append-only, upsert, keep dropped rows, API key redacted in logs); `data_date` and per-series publication lag; carry-forward limits; composite that works with one indicator disabled and reports the count.
**Uses:** httpx2, tenacity, FRED API via key from environment.
**Addresses:** Freshness and completeness, degraded-mode composite, persistence of raw inputs.
**Avoids:** FRED loss (4), put/call source (13), stale-as-live (3).

### Phase 4: Breadth
**Rationale:** Largest and riskiest data work; EOD first. After this phase all seven indicators exist and the composite is complete. (Architecture slice 4; PITFALLS P2, P3, P6, P8.)
**Delivers:** Dated membership table and sanity-checked constituent refresh (reject counts outside about 495-510); bulk EOD download with coverage threshold; strength (ratio of highs minus lows over eligible members); McClellan closed form with anchor date; per-universe version stored; split test.
**Uses:** yfinance (small thread count, throttled), openpyxl only for the SPY fallback.
**Addresses:** Complete seven-indicator composite; survivorship documentation.
**Avoids:** Yahoo breakage (2), survivorship (6), McClellan start-date drift (8), coverage as silent default (Architecture Anti-pattern 5).

### Phase 5: Live operation
**Rationale:** Needs all indicators working at EOD. Must be verified during market hours and across a half day or holiday. (Architecture slice 5; PITFALLS P5.)
**Delivers:** Reconciling tick job in the FastAPI lifespan (one worker; `max_instances=1`, `coalesce=True`); fast-tier intraday quotes; breadth sweep with circuit breaker; finalisation of D on data arrival with a deadline; reboot and catch-up tests; `/health` failing on data age; systemd unit with `MemoryMax=` and swap.
**Addresses:** Live and EOD modes, scheduled refresh, restart without duplicates, health.
**Avoids:** Overlapping scheduler runs, intraday constituent polling, exposure of the service (1), 429 storms.

### Phase 6: Dashboard and export
**Rationale:** Pure API consumer; standard patterns. (Architecture slice 6; PITFALLS P6.)
**Delivers:** Static dashboard (score, zone, live/EOD, comparisons, history chart with zone bands and range selector, components panel with staleness); methodology page; disclaimer; CSV and JSON export; ETag caching; optional API key.
**Uses:** Jinja2, vendored uPlot.
**Addresses:** Dashboard, methodology, ETag.
**Avoids:** Branding confusion (UX pitfalls), round-half-even display rounding (use Decimal).

### Phase 7: CNN comparison and tuning
**Rationale:** Needs full history and the recompute path. Optionally begin recording CNN values from Phase 3 (manual or CSV) so comparison has data. (Architecture slice 7; PITFALLS P4.)
**Delivers:** CSV import of CNN reference values (private table); comparison report with MAE, RMSE, mean signed error, correlations, zone agreement, per-component error; rescore under a new `method_version`; holdout period.
**Addresses:** CNN comparison report, tuning.
**Avoids:** Tuning to CNN (14); CNN as runtime dependency.

**Phase ordering rationale:**
- Terms and source feasibility come first because the owner's decisions can invalidate the price, put/call and OAS adapters and the whole design.
- The engine and as-of rules come before any breadth code, so look-ahead and staleness are designed in, not retrofitted.
- Daily-only sources come before breadth because FRED's archive is time-critical and breadth is the largest data risk.
- The API is early (Phase 1) because it is the core value and the place that must never block on providers.

### Disagreements between the research reports (not silently resolved)

- **Breadth refresh cadence.** STACK proposes a slow tier every 30-60 minutes (configurable, or EOD only). ARCHITECTURE proposes a slow tier every 15 minutes (default), throttled at 2-5 requests per second. PITFALLS argues against any intraday constituent polling and recommends one daily batch after the close. Decision needed: the 15-minute default assumes Yahoo will tolerate about 503 requests per sweep from the VPS; this has not been tested. Recommend: start with EOD-only breadth (Phase 4) and measure before enabling intraday sweeps (Phase 5).
- **Normalisation window.** ARCHITECTURE's depth table is built around W=252 and W=504; STACK and PITFALLS use 252 with 504 as a sensitivity case. FRED's three-year limit cannot support W=504 plus a full one-year backfill without margin (756 of about 793 observations). Decision needed before Phase 2: pick W, and if 504 is chosen, FRED must be archived early and the junk-bond score must be treated as depth-limited.
- **Carry-forward limit.** PITFALLS suggests 2 sessions; ARCHITECTURE suggests 3 sessions beyond the expected lag; FEATURES recommends a limited number of trading days without fixing it. Decision needed: pick one number and make it configuration.
- **Build order and phase labels.** ARCHITECTURE: seven slices (calendar and API first, CNN last). FEATURES: data and history depth, then scoring and storage, then API, then backfill and comparison, then dashboard, then alerts (API later). PITFALLS: P1-P7 labels with the source feasibility spike and FRED archive as P1. This summary follows ARCHITECTURE's order with PITFALLS' labels, and FEATURES' API-after-scoring order is not adopted because the architecture requires the as-of view before scoring code exists. The roadmapper should confirm.
- **FRED storage.** STACK recommends not persisting FRED raw values by default (per-source flag, off). ARCHITECTURE and PITFALLS recommend archiving FRED immediately and appending. This is the owner's terms decision (Owner decisions 2); until decided, Phase 3 FRED work must be written so the persistence choice is a single flag.
- **Yahoo history depth.** Earlier research and the original PROJECT.md assumed about two years. STACK, ARCHITECTURE and PITFALLS all observed deeper Yahoo history (10 years, 1254-row five-year pull). The corrected PROJECT.md note applies: Yahoo is not the depth constraint; FRED is.
- **Zone edges.** FEATURES recommends half-open intervals on the one-decimal score (`<25`, `25 to <45`, `45 to <55`, `55 to <75`, `>=75`). PITFALLS suggests `<=55` and `<=75` on the same one-decimal score. The two differ only at exact edge values; pick one and document it (owner decision 6).
- **Minimum component count.** FEATURES and ARCHITECTURE agree: below 5 of 7, do not publish a new composite; keep the last one and mark it stale. PITFALLS leaves the withhold-versus-average choice open. Adopt the FEATURES and ARCHITECTURE rule.

### Research Flags

Phases likely needing deeper research or a spike during planning:
- **Phase 1:** The Yahoo IP-block spike and bulk behaviour from the VPS are untested. The put/call and FRED terms decisions gate the phase. Owner input required.
- **Phase 3:** Cboe put/call publication time (only observed as 403 before publication) and the undocumented JSON path's permanence need a measured schedule. FRED API access method (the keyless CSV works, the API was not exercised).
- **Phase 4:** Point-in-time S&P 500 membership source (current list has survivorship bias; `hanshof/sp500_constituents` and `index-constitution` are unvalidated). Yahoo's behaviour for a full 503-symbol daily batch was not load-tested. McClellan and normalisation variants need the comparison framework.
- **Phase 5:** Intraday Yahoo behaviour and safe cadence from the VPS; reboot and missed-close catch-up; behaviour on an early-close and holiday.
- **Phase 7:** CNN's current terms and methodology (not retrieved); tolerance agreed before tuning.

Phases with standard patterns (skip research-phase):
- **Phase 2:** Pure-function indicator scoring, backfill loop, truncation tests are well-understood once the as-of view is defined.
- **Phase 6:** Static dashboard with Jinja2 and uPlot, CSV/JSON export, ETag caching.
- **Deployment (systemd, uv, SQLite WAL):** Documented patterns; verify the WAL-reset SQLite version at startup.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH (versions), MEDIUM (operations) | Versions and wheel resolution checked against registries on 2026-12-16; Python 3.14 resolution and smoke tests done on 3.13 macOS only; nothing has run on the VPS |
| Features | LOW (external facts), MEDIUM (categorisation) | CNN terms unverified (HTTP 451); CNN endpoint behaviour from third-party clients; categories and priorities are engineering judgement |
| Architecture | MEDIUM-HIGH | Calendar and source behaviour probed on 2026-12-16; design is engineering judgement; breadth throughput on synthetic data only |
| Pitfalls | MEDIUM | Direct observations and computations are strong; several items marked unverified; the Cboe publication time and Yahoo bulk limits are unmeasured |

**Overall confidence:** MEDIUM. The engineering path is well-supported. The legal and terms position of the data sources is the weakest part and is not resolved by research.

### Gaps to Address

- **Terms of use for Yahoo, Cboe, FRED/ICE and CNN:** not verified in full; owner decision required before the data layer is built. Not legal advice.
- **Yahoo bulk and intraday behaviour from the VPS:** not load-tested; spike in Phase 1 and re-measure in Phase 5. Safe request rates are undocumented.
- **Cboe put/call publication time and file permanence:** measure over several weeks; the JSON path is undocumented.
- **Point-in-time S&P 500 membership:** no validated source; plan to snapshot membership daily from launch and document backfill bias until then.
- **Breadth cadence and normalisation window:** see Disagreements; both must be decided before Phases 2 and 5.
- **Tolerance against CNN:** the MAE 10 and correlation 0.8 targets are judgement; confirm after the first comparison.
- **Put/call and VIX equivalence to CNN's inputs:** CNN's exact choice of put/call series (equity, total or index) is unconfirmed.
- **Zone boundaries and the PRD's integer ranges:** owner confirmation needed.
- **Adjusted versus raw for `^GSPC`:** price index versus total-return stock series; document or choose.

## Sources

### Primary (HIGH confidence, observed 2026-12-16)
- PyPI and npm registries — package versions, dates, dependencies (STACK)
- Cboe daily options statistics JSON and `equitypc.csv` — coverage, field names, publication behaviour (STACK, ARCHITECTURE, PITFALLS)
- FRED series pages and `fredgraph.csv` downloads for `BAMLH0A0HYM2`, `BAMLC0A0CM` — three-year limit notice, row counts (STACK, ARCHITECTURE, PITFALLS)
- FRED legal terms and API terms of use — storage prohibition (STACK)
- Yahoo terms of service — automated access clause (STACK, PITFALLS)
- Cboe terms — usage and derivative-work clauses (STACK, PITFALLS)
- Yahoo chart and quote endpoints — history depth, 429 behaviour, `BRK-B` mapping, intraday state (STACK, ARCHITECTURE, PITFALLS)
- exchange-calendars 4.13.4 (run locally) and its installed source — XNYS sessions, early closes, default bound (ARCHITECTURE, PITFALLS)
- Constituent sources (datasets CSV, SPY holdings xlsx) — counts and set comparison (STACK)
- SQLite WAL documentation — WAL-reset bug versions (STACK)

### Secondary (MEDIUM confidence)
- StockCharts McClellan Summation Index; McOscillator volume-method note (ARCHITECTURE, PITFALLS)
- APScheduler user guide and PyPI metadata (STACK, ARCHITECTURE)
- yfinance price adjustment documentation and rate-limit issues (PITFALLS, ARCHITECTURE)
- NYSE holiday and early-closing calendars and 2025-01-09 closure notice (PITFALLS)
- Historical constituents: `hanshof/sp500_constituents`, `index-constitution` (PITFALLS, ARCHITECTURE; not validated)
- Starlette deprecation warning observed locally (STACK)

### Tertiary (LOW confidence, needs validation)
- CNN 2015 Terms of Service (search summary only); current CNN terms not readable (HTTP 451); ToS;DR record (FEATURES)
- CNN graphdata endpoint behaviour via third-party client code (FEATURES, ARCHITECTURE)
- `whit3rabbit/fear-greed-data` third-party archive; `aurvl/FGIndexEstimator` replication (RMSE about 14 and correlation about 0.50 for an equal-weighted percentile variant; train/test split unclear) (FEATURES)
- alternative.me and SentiSense API notes (FEATURES, vendor)
- almanac PR on the Cboe definition change (single unofficial source) (ARCHITECTURE)
- yfinance 429 reports and related issues (PITFALLS)

---
*Research completed: 2026-12-16*
*Ready for roadmap: yes, once the owner decisions on terms and the breadth and window disagreements are recorded in PROJECT.md*
