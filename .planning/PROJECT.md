# Fear & Greed Index Service

## What This Is

A personal, self-hosted service that computes an independent market sentiment index from 0 (Extreme Fear) to 100 (Extreme Greed), modeled on the seven indicators of CNN's Fear & Greed Index. It serves the current and historical readings over a JSON HTTP API for the owner's other programs, with a lightweight web dashboard for inspection.

Source document: `Fear_and_Greed_Index_PRD.docx` (v1.3, 2026-12-16).

## Core Value

Other programs can always get a current, trustworthy reading from the API.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Ingest free public data for all seven indicators, with fallback sources where feasible
- [ ] Score each indicator 0–100 with a documented historical-deviation method and correct directionality
- [ ] Compute the composite as the equal-weighted mean of the seven scores, to one decimal place, with sentiment zone
- [ ] Compare scores against CNN's published values and tune the method to reduce the gap
- [ ] Refresh every 1–5 minutes (configurable) during U.S. market hours
- [ ] Return the last End-of-Day reading outside market hours, marked as EOD
- [ ] Handle missing or delayed data gracefully (previous value or marked incomplete)
- [ ] Store raw inputs, normalized scores and timestamps
- [ ] Backfill at least one year of daily scores so history works from day one
- [ ] Serve `/api/v1/current`, `/api/v1/history`, `/api/v1/components` and `/api/v1/health` as JSON
- [ ] Dashboard: current score and zone, live/EOD indicator, history chart, components with raw values, comparisons (previous day, week, month, year), CSV/JSON export
- [ ] Methodology page or endpoint explaining every score
- [ ] Run as a long-running service that survives reboots on a personal VPS
- [ ] No hard-coded API keys; optional API authentication; listen on localhost by default

v1 also includes webhook alerts on zone changes, recalculating history, per-score explanations and an S&P 500 chart overlay. Detail and REQ-IDs are in `REQUIREMENTS.md`.

### Out of Scope

- Sub-second or websocket streaming — polling the API is enough
- Trading signals or automated trading — this is a measurement tool
- Native mobile apps — the web dashboard covers human viewing
- Commercial redistribution under the "Fear & Greed" name — legal and branding risk
- Exact replication of CNN's scores — CNN does not publish its scaling formula
- Automated collection from CNN in v1 — terms could not be read; comparison uses CSV import

## Context

**Indicators** (higher score always means greed):

| Indicator | Raw measure | Higher score when | Free source |
|---|---|---|---|
| Market momentum | S&P 500 vs. 125-day average | Above average | Yahoo `^GSPC` |
| Stock price strength | New 52-week highs minus lows | More highs | Computed from S&P 500 stocks |
| Stock price breadth | McClellan Volume Summation | Positive / rising | Computed from S&P 500 stocks |
| Put and call options | 5-day average equity put/call ratio | Ratio is low | Cboe daily JSON files |
| Market volatility | VIX vs. 50-day average | VIX below average | Yahoo `^VIX` |
| Safe haven demand | 20-day stock return minus bond return | Stocks outperform | Yahoo `^GSPC`, `TLT` |
| Junk bond demand | High-yield vs. investment-grade spread | Spread is narrow | FRED OAS series, or `HYG`/`LQD` proxy |

**Zones:** under 25 Extreme Fear, 25 to under 45 Fear, 45 to under 55 Neutral, 55 to under 75 Greed, 75 and over Extreme Greed (decided 2026-12-17; differs from the PRD at exactly 55 and 75).

**Data availability, tested 2026-12-16:** Yahoo's chart endpoint returned ten years of daily data (the range requested) for `^GSPC`, `^VIX`, `TLT`, `HYG`, `LQD` and `AAPL`. It did not return `^NYHGH`, `^NYHL`, `^NYSI`, `C:NYSI`, `^NYAD`, `^CPC` or `^CPCE`.

**Validation so far:** the PRD's check (seven CNN component scores averaging 22.51 against a published 22.54) confirms the equal-weighted mean only. It does not test how raw data becomes each component score.

**Source terms (from research, not a legal review):** Yahoo prohibits automated collection without permission; Cboe restricts storage and derived indexes; FRED prohibits storing or caching its content. The owner has seen this and chose to use these sources and store raw data for a personal project.

**Open questions:**
- Normalization: percentile rank or clipped z-score, and a 252 or 504 day window
- Put/call: Cboe's undocumented daily JSON files have data from 2019-10-07; publication time not measured
- How close to CNN is good enough (no numeric tolerance set)
- Rate limits and terms of use of each source at the chosen refresh interval

## Constraints

- **Budget**: Free data sources — chosen over paid breadth data
- **Deployment**: Docker or systemd on a personal Ubuntu VPS, 1–2 vCPU and 1–2 GB RAM
- **Tech stack**: PRD suggests Python with FastAPI, a simple in-process scheduler and SQLite — suggestions, to be confirmed by research
- **Data**: Yahoo's interface is unofficial and can change or rate-limit, and its terms restrict automated use — needs fallbacks and graceful degradation
- **Branding**: Never present output as CNN's index; label it an independent calculation — not affiliated with CNN or Warner Bros. Discovery
- **Use**: Personal educational and research use; not financial advice

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Own documented scoring method, compared and tuned against CNN | Transparency with a reference point; exact match not possible | — Pending |
| API for other programs is the priority over dashboard and score refinement | Stated core value | — Pending |
| Compute highs/lows and McClellan from S&P 500 stocks | Free, fewer downloads and rate-limit problems; differs from CNN's NYSE-wide measure | — Pending |
| Breadth and highs/lows update daily in v1 | Avoids heavy Yahoo request volume; departs from the PRD's 1–5 minutes | — Pending |
| Zone edges at 25, 45, 55, 75 as lower bounds | No gaps for decimal scores | — Pending |
| CNN reference values imported from CSV | Keeps the service from contacting CNN | — Pending |
| Vertical MVP roadmap | Working service first, then slices | — Pending |
| Backfill historical daily scores | Charts and comparisons work on day one | — Pending |
| Store raw inputs as well as scores | Past inputs can be inspected and history recalculated; owner chose this knowing sources restrict storage | — Pending |
| Use FRED spread data for junk bond demand | Closer to CNN's measure than an ETF proxy; only 3 years available and FRED restricts storing it | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-12-17 after requirements*
