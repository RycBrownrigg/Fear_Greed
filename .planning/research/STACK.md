# Stack Research

**Domain:** Self-hosted market sentiment index service (data ingestion, indicator computation, JSON API, light dashboard) on a 1-2 vCPU / 1-2 GB Ubuntu VPS
**Researched:** 2026-12-16
**Confidence:** HIGH for versions and data-source availability; MEDIUM for operational behaviour (rate limits, long-run reliability)

**Confidence key**
- HIGH: observed directly from the primary source on 2026-12-16 (PyPI/npm registry, live endpoint, official page)
- MEDIUM: official documentation not exercised, or sound engineering judgement on verified facts
- LOW: secondary sources or unverified

## Headline findings

1. **Put/call is solved.** Cboe publishes a free daily JSON file with the equity put/call ratio from 2019-10-07 to the previous session. The old `equitypc.csv` covers 2006-11-01 to 2019-10-04 and is frozen. (HIGH)
2. **FRED serves only 3 years of both OAS series.** `BAMLH0A0HYM2` and `BAMLC0A0CM` run 2023-12-18 to 2026-12-15, about 793 observations. (HIGH)
3. **FRED's terms prohibit storing or caching its content**, which conflicts with the "store raw inputs" requirement. Needs an owner decision. (HIGH)
4. **Two inputs are never same-day during market hours.** Cboe posts day T at about 21:30-22:30 ET. FRED posts day T on the morning of T+1. (HIGH for observed times)
5. **yfinance makes one request per ticker**, so refreshing 500 stocks every 1-5 minutes is not viable. Use tiered refresh. (HIGH for the behaviour, MEDIUM for the consequence)

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| Python | 3.14.x | Runtime | Current mature line (3.14.11); the whole set below resolves on it with binary wheels only for x86_64 Linux. 3.15 is two months old, so wait | HIGH |
| Ubuntu | 26.04 LTS | Host OS | Current LTS, supported to 2031. 24.04 also works because uv supplies Python | MEDIUM |
| uv | 0.13.17 | Python install, venv, lockfile, run | One tool, reproducible `uv.lock`, no compiling on a small VPS | HIGH |
| FastAPI | 0.168.1 | JSON API and dashboard page | Typed response models, automatic OpenAPI docs for the programs that consume the API | HIGH |
| Uvicorn | 0.58.0 | ASGI server | Standard for FastAPI. Run **one worker** so there is one scheduler | HIGH |
| Pydantic / pydantic-settings | 2.14.4 / 2.16.4 | Response schemas; env-based config | `SecretStr` for keys, no hard-coded secrets | HIGH |
| APScheduler | 3.11.3 | In-process scheduling | Stable line. 4.0 has been alpha since 2022 (last 4.0.0a6, 2025-04). Use `BackgroundScheduler`, because the jobs are blocking pandas and network work | HIGH |
| SQLite (stdlib `sqlite3`) | bundled with Python | Storage | One writer, a few thousand rows a year. No server, no ORM. Use WAL mode | HIGH |
| pandas | 3.1.2 | Indicator computation | Rolling windows, z-scores, percentile ranks, EMAs for McClellan are built in | HIGH |
| NumPy | 2.5.5 | Array maths under pandas | Required by pandas | HIGH |
| systemd | distro | Process supervision | Lower overhead than Docker on 1 GB; restarts on boot; journald logs | MEDIUM |

Memory check: importing this stack, building the NYSE calendar and holding five 1260x503 float frames peaked at about 156 MB RSS (macOS arm64, Python 3.13; not measured on the VPS). A 1 GB VPS is enough. (MEDIUM)

### Supporting Libraries

| Library | Version | Purpose | When to Use | Confidence |
|---------|---------|---------|-------------|------------|
| yfinance | 1.8.0 | Yahoo daily and latest prices | Primary price source. Handles Yahoo's cookie/crumb and browser impersonation (through `curl_cffi`), which you should not rewrite | HIGH (version), MEDIUM (reliability) |
| httpx2 | 2.18.1 | HTTP for Cboe, FRED, constituents, Alpaca | Pydantic-maintained successor to httpx. Starlette 1.10.0 deprecates `httpx` in its test client. Has `MockTransport` for tests. Needs Python 3.11+ | HIGH |
| exchange-calendars | 4.13.4 | NYSE sessions, holidays, early closes (`XNYS`) | Market-hours gating and EOD marking | HIGH |
| tenacity | 9.2.1 | Retry with backoff and jitter | Every outbound fetch. Do not retry hard on rate-limit errors | HIGH |
| Jinja2 | 3.1.6 | Dashboard and methodology HTML | Server-rendered pages, no build step | HIGH |
| openpyxl | 3.1.5 | Read SPY holdings xlsx | Only for the constituent fallback | HIGH |
| uPlot | 1.6.32 | History chart | Small, built for time series, plain script tag. Vendor the file into `static/` instead of loading from a CDN | MEDIUM |

Use `logging` from the standard library. journald already adds timestamps and filtering.

### Development Tools

| Tool | Version | Purpose | Notes |
|------|---------|---------|-------|
| ruff | 0.17.7 | Lint and format | Replaces black, isort, flake8 |
| mypy | 2.5.0 | Type check | Strict on the scoring module |
| pytest | 9.2.0 | Tests | Save recorded Cboe, FRED, Yahoo responses as fixtures; no live calls in tests |
| time-machine | 3.6.0 | Freeze time | Holidays, early close, DST, publication lag |

## Data Sources

### Source map

| Indicator input | Primary | Fallback | Freshness | Confidence |
|-----------------|---------|----------|-----------|------------|
| S&P 500 index (`^GSPC`) | yfinance | Carry forward, mark stale (SPY via Alpaca as an approximate proxy) | Intraday | HIGH history, LOW intraday latency |
| VIX (`^VIX`) | yfinance | Cboe `VIX_History.csv` (daily, from 1990) | Intraday; fallback EOD | HIGH |
| `TLT`, `HYG`, `LQD` | yfinance | Alpaca | Intraday | MEDIUM |
| S&P 500 stocks | yfinance | Alpaca | Tiered, see below | MEDIUM |
| Equity put/call | Cboe daily JSON | Carry forward, mark stale. No second free source found | Day T at ~21:30-22:30 ET | HIGH |
| HY and IG OAS | FRED | `HYG`/`LQD` proxy | Day T on T+1 morning | HIGH |
| S&P 500 constituents | `datasets/s-and-p-500-companies` CSV | SPY holdings xlsx, then a snapshot committed to the repo | Daily check | HIGH |

### Cboe put/call ratio

```
https://cdn.cboe.com/data/us/options/market_statistics/daily/YYYY-MM-DD_daily_options    (2019-10-07 onward, JSON)
https://cdn.cboe.com/resources/options/volume_and_call_put_ratios/equitypc.csv           (2006-11-01 to 2019-10-04, frozen)
https://cdn.cboe.com/api/global/us_indices/daily_prices/VIX_History.csv                  (VIX fallback, current)
```

What was observed (HIGH):
- Value is in `ratios[]` under `"EQUITY PUT/CALL RATIO"`, as a 2-decimal string.
- `"EQUITY OPTIONS"` holds call and put volume. Compute put/call from volume to get more precision (2026-12-15: 1443224 / 2194436 = 0.6577, published 0.66).
- A weekend, holiday, not-yet-published or out-of-range date returns **HTTP 403** (S3 AccessDenied), not 404. Check the exchange calendar first so 403 on a trading day means "missing".
- All weekdays in Oct 2019, Jan 2024, Mar 2025 and Nov 2026 were present except market holidays. The full 2019-2026 range was not walked.
- A missing equity ratio must not be read as zero. Validate the value is in a plausible range (for example 0.2 to 2.0).

The JSON path is undocumented and can change without notice. Backfill needs roughly 760 requests once (252 output days + 504-day window + 5-day average); pace them, then fetch one file a day. Seven years are available, far more than needed.

### FRED OAS series

- History: 3 years only. The series pages say: "Starting in April 2026, this series will only include 3 years of observations." (HIGH)
- That is just enough for a 252-day backfill with a 504-day window (756 of ~793 observations). A longer backfill or window needs the proxy, or ICE directly. (HIGH for counts)
- Use the official API (`api.stlouisfed.org/fred/series/observations`, free key from an env var) through httpx2. The keyless `fredgraph.csv?id=...` download works and was used for verification, but is not the documented programmatic route. The API itself was not exercised here. (MEDIUM)
- Do not use `fredapi` 0.5.2 (last release 2024-05); the call is one GET.
- Proxy caveat: an `HYG`/`LQD` price ratio is not a spread. The two funds have different duration, so rate moves leak into it. Label it as a different measure and score it against its own history; never splice it onto OAS values. (MEDIUM)

### S&P 500 constituents

| Source | Result on 2026-12-16 |
|--------|----------------------|
| `https://raw.githubusercontent.com/datasets/s-and-p-500-companies/main/data/constituents.csv` | 503 symbols, last data commit 2026-12-07, parse with stdlib `csv`. Sourced from Wikipedia, CC-BY-SA-4.0 |
| `https://www.ssga.com/us/en/intermediary/library-content/products/fund-data/etfs/us/holdings-daily-us-en-spy.xlsx` | 505 rows as of 2026-12-15; after dropping the cash row `-` and `2602335D`, identical to the CSV. Independent of Wikipedia |
| Wikipedia list page | 503 symbols, same set. Not independent of the primary; needs HTML parsing |
| iShares IVV holdings CSV URL | Returned an HTML page, not CSV. Do not use |

Rules: map `.` to `-` for Yahoo (`BRK.B` to `BRK-B`); reject a list outside roughly 495-510 symbols and keep the last good one; store a dated membership snapshot. A backfill using today's members has survivorship bias. Document it; point-in-time lists exist, but Yahoo may not have prices for delisted names. (HIGH for results, MEDIUM for bias handling)

### Yahoo through yfinance

- `range=10y` on the chart endpoint returned 2512 daily rows for `^GSPC`. The "about two years" in PROJECT.md is not a limit. (HIGH)
- Download **at least 5 years**: 52-week highs/lows need 252 (lookback) + 504 (window) + 252 (backfill) = about 4 years, plus McClellan warm-up. (HIGH, arithmetic)
- `download()` defaults to `auto_adjust=True` and `threads=True`. It calls `Ticker.history` once per symbol. Set a small thread count. (HIGH)
- Adjusted prices are rewritten after splits and dividends. Re-download the full window nightly instead of appending to a cached series. (MEDIUM)
- Yahoo publishes no rate limit. `YFRateLimitError` is the signal; back off for minutes, not seconds. (LOW on thresholds)
- Set `yf.set_tz_cache_location()` to a writable state directory, or a hardened systemd unit will fail to write the default cache.
- A bulk 503-symbol download was **not** tested. Spike it early from the VPS IP, since datacentre addresses may be treated differently.

**Tiered refresh** (MEDIUM):

| Tier | Data | Cadence |
|------|------|---------|
| Fast | `^GSPC`, `^VIX`, `TLT`, `HYG`, `LQD` (5 requests) | Every 1-5 min in market hours |
| Slow | 503 constituents, latest bar | Every 30-60 min, configurable; can be EOD only |
| Nightly | Full constituent history, Cboe file, constituent list | After ~22:30 ET, then finalize the day's EOD score |
| Morning | FRED OAS | After ~10:30 ET, revise the previous day's score |

For comparison, 503 symbols every 5 minutes is about 39,000 requests a day.

### Alpaca (optional fallback for stocks and ETFs)

Free Basic plan: 200 historical calls/min, history since 2016, real-time from IEX only, latest 15 minutes of historical data restricted. Needs a free account and keys. No index data. Call it over httpx2; no SDK needed. Official docs only, not exercised. (MEDIUM)

## Source terms (owner decision needed)

All three main sources restrict what this project does. Personal use lowers the practical risk but does not remove the clauses.

| Source | What the terms say | Effect |
|--------|--------------------|--------|
| FRED | Personal non-commercial use allowed. Prohibits to "store, cache, or archive any portion of the FRED Services or FRED Content" or put it in a database. ICE series notes also bar furnishing the data to third parties | Conflicts with storing raw OAS values |
| Cboe | One copy for personal non-commercial use; otherwise no copying or storing in a retrieval system | Conflicts with storing the put/call history |
| Yahoo | No automated collection without express permission | Applies to the whole price feed |

Recommendation: make each source a swappable adapter with a per-source `persist_raw` flag. For FRED, default it to off: re-fetch the 3-year window (about 13 KB per series) into memory and persist only the derived score. An in-memory copy is still arguably a cache, so this reduces exposure and does not settle it. The cost is that old junk-bond scores cannot be recomputed once observations age out. Never expose raw OAS values outside the owner's own use. (HIGH on the quoted terms; this is not legal advice)

## Installation

```bash
uv init --python 3.14
uv add fastapi==0.168.1 uvicorn==0.58.0 pydantic-settings==2.16.4 apscheduler==3.11.3 \
       yfinance==1.8.0 pandas==3.1.2 numpy==2.5.5 httpx2==2.18.1 \
       exchange-calendars==4.13.4 tenacity==9.2.1 jinja2==3.1.6 openpyxl==3.1.5

uv add --dev pytest==9.2.0 ruff==0.17.7 mypy==2.5.0 time-machine==3.6.0

# on the VPS
uv sync --frozen --no-dev
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| APScheduler in process | systemd timers running a one-shot ingest command | If memory is tight or the API must stay isolated from ingest crashes. SQLite WAL supports the two processes |
| systemd | Docker Compose (Engine 29) | If you want an identical image across machines. Use a `python:3.14-slim` base, a volume for the database |
| stdlib `sqlite3` | SQLAlchemy 2.1.10 + Alembic 1.20.1 | If the schema grows or Postgres becomes likely. For now, numbered SQL migrations with `PRAGMA user_version` suffice |
| pandas | Polars | Far larger universes. At 503 x 1260 it gains nothing and yfinance already returns pandas |
| exchange-calendars | pandas-market-calendars 5.7.2 | It wraps exchange-calendars; useful only for calendars the latter lacks |
| Jinja2 + uPlot | TradingView Lightweight Charts 5.4.0 | If you want financial-chart interaction; accept its attribution requirement |
| uvicorn bound to localhost | Caddy 2.11 reverse proxy | Only when other machines must reach the API: automatic TLS, plus an API key |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Stooq CSV as a fallback | Now answers with a JavaScript proof-of-work page, not data (observed) | Alpaca |
| `equitypc.csv` as the live put/call source | Ends 2019-10-04 (observed) | Cboe daily JSON |
| `cdn.cboe.com/api/global/delayed_quotes/...` | Returned a Cloudflare 403 block (observed) | yfinance, `VIX_History.csv` |
| Hand-written Yahoo scraping with `requests` | Cookie/crumb and TLS fingerprinting break it | yfinance |
| `httpx` for new code | Deprecated by Starlette's test client; the FastAPI/Starlette tooling has moved on | httpx2 |
| APScheduler 4.0 alpha | Pre-release, different API | 3.11.3 |
| Multiple Uvicorn/Gunicorn workers | Each starts its own scheduler, duplicating fetches and writes | One worker |
| Celery, RQ, Redis, Kafka | A broker for a handful of timed jobs wastes memory | APScheduler |
| Postgres, TimescaleDB, InfluxDB | A server process for a tiny dataset | SQLite |
| Airflow, Prefect, Dagster | Larger than the whole VPS budget | APScheduler |
| React/Vue SPA, Streamlit, Dash, Grafana | Node build or heavy second service for one page | Jinja2 + vanilla JS + uPlot |
| TA-Lib, pandas-ta | The needed maths is a few lines of pandas | pandas |

## Stack Patterns by Variant

**If the VPS has only 1 GB:**
- Use systemd, one worker, add a 1 GB swap file, set `MemoryMax=` on the unit
- Because the nightly full download is the memory peak

**If Yahoo blocks the VPS IP:**
- Switch the constituent and ETF adapter to Alpaca; take VIX from Cboe
- `^GSPC` then needs a SPY proxy, with its own history
- Because adapters behind one interface make this a config change

**If the FRED storage clause is unacceptable:**
- Use the `HYG`/`LQD` proxy as primary and skip FRED
- Because it removes one restricted source, at the cost of fidelity

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| pandas 3.1.2 | numpy >=2.3.3 on Python 3.14 | pandas 3 changed copy-on-write and string dtype defaults; ignore pre-3.0 examples |
| numpy 2.5.5 | Python >=3.12 | |
| fastapi 0.168.1 | starlette >=1.6.0 (resolves 1.10.0), Python >=3.11 | Pulls `opentelemetry-api` |
| yfinance 1.8.0 | curl_cffi >=0.17 (resolves 0.17.1) | Also pulls `requests`, `lxml`, `peewee`, `protobuf`, `websockets` |
| httpx2 2.18.1 | Python >=3.11 | Not a drop-in import for `httpx` |
| exchange-calendars 4.13.4 | pandas >=1.5 | Default calendar ends one year after **process start**. Rebuild daily or pass `end`, or a long-running service drifts toward the edge |
| SQLite | WAL mode | A rare WAL-reset corruption bug affects 3.7.0-3.51.2 (fixed 3.51.3, backports 3.50.7 and 3.44.6). Log `sqlite3.sqlite_version` at startup; distro builds may carry the backport |

Verification scope: the runtime pins resolved for Python 3.14 on x86_64 Linux using wheels only. Install and import were smoke-tested on Python 3.13 on macOS. Nothing has run on the target VPS.

## Sources

All accessed 2026-12-16.

- https://pypi.org/pypi/PACKAGE/json and https://registry.npmjs.org/PACKAGE — versions, dates, dependencies (HIGH)
- https://endoflife.date/api/python.json, ubuntu.json, docker-engine.json, caddy.json — release status (MEDIUM)
- https://cdn.cboe.com/data/us/options/market_statistics/daily/ and `/resources/options/volume_and_call_put_ratios/equitypc.csv` — live probes, coverage, publication times from `Last-Modified` (HIGH)
- https://www.cboe.com/terms/ — usage terms (HIGH)
- https://fred.stlouisfed.org/series/BAMLH0A0HYM2 and /BAMLC0A0CM, plus `fredgraph.csv` downloads — 3-year limit, ICE notices (HIGH)
- https://fred.stlouisfed.org/legal/terms/ and https://fred.stlouisfed.org/docs/api/terms_of_use.html — storage prohibition (HIGH)
- https://legal.yahoo.com/us/en/yahoo/terms/otos/index.html — automated access clause (HIGH)
- Constituent URLs listed above — live probes and set comparison (HIGH)
- https://docs.alpaca.markets/us/docs/about-market-data-api — free plan limits (MEDIUM)
- https://apscheduler.readthedocs.io/en/3.x/userguide.html — job defaults (MEDIUM)
- https://sqlite.org/wal.html — WAL-reset bug (HIGH)
- https://github.com/pydantic/httpx2 (via PyPI) and the Starlette deprecation warning observed locally (HIGH)
- Installed source of yfinance 1.8.0 and exchange-calendars 4.13.4 — download and calendar behaviour (HIGH)

---
*Stack research for: self-hosted market sentiment index service*
*Researched: 2026-12-16*
