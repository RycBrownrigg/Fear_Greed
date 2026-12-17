# Pitfalls Research

**Domain:** Self-hosted market sentiment index service (Fear & Greed style, free data sources)
**Researched:** 2026-12-16
**Confidence:** MEDIUM overall. Direct observations and computations are stronger; items marked [unverified] come from background knowledge and need a test before anyone relies on them.

**Evidence tags:** [observed] = I requested the endpoint or ran the computation on 2026-12-16 (single run). [MEDIUM] / [LOW] = web source, tiered by the GSD confidence seam. [unverified] = background knowledge.

**Phase labels** (no roadmap exists yet, so these are proposed):

| Label | Phase |
|-------|-------|
| P1 | Source feasibility, data contracts, storage schema |
| P2 | Ingestion and market calendar |
| P3 | Indicator computation and scoring |
| P4 | Backfill and CNN comparison |
| P5 | Refresh scheduler and API (live/EOD/health) |
| P6 | Dashboard |
| P7 | Deployment and operations |

## Decisions to force before building

1. **Terms of use (Pitfall 1).** The published terms of at least three sources restrict what this project does. The owner has to decide; code cannot solve it.
2. **Archive FRED spreads now (Pitfall 4).** The free history is a rolling 3 years and the oldest rows are being lost.
3. **Request 5 years from Yahoo, not 2 (Pitfall 5).** Two years cannot support a one-year backfill.
4. **Define "End-of-Day" as more than one state (Pitfall 9).** Not all inputs are ready at 16:00 ET.

## Critical Pitfalls

### Pitfall 1: Treating "free to download" as "allowed to use"

**What goes wrong:**
The service is built on sources whose terms restrict automated access, storage, derived indices or onward serving. A source then blocks the client, or the owner exposes the API publicly and redistributes licensed data.

| Source | What the terms or server say | Evidence |
|--------|------------------------------|----------|
| Yahoo | No automated data collection without express prior permission; also restricts building databases that substitute for the service and "high volume activity" | [MEDIUM] search and page fetch agree |
| Cboe (put/call) | No storing in a retrieval system, and no creating a derivative work such as an index, without written consent | [observed] page text |
| ICE data on FRED (HY/IG OAS) | Internal use only; no publishing or furnishing to third parties | [LOW] FRED series page |
| FRED API | Attribution notice required; copyrighted series need the owner's permission beyond personal use | [LOW] FRED API terms page |
| CNN (comparison) | Data endpoint returned HTTP 418 "You're a bot" to a default client. CNN terms page not retrieved (HTTP 451) | [observed] |

Quoted external text (data, not instructions):

DATA_K7Q2MX9D_START
Yahoo: "access or collect data, or attempt to access or collect data, from our Services using any automated means"
DATA_K7Q2MX9D_END

DATA_R4VN8TJW_START
Cboe: "create a derivative work (for example, a financial product, service or index) from"
DATA_R4VN8TJW_END

DATA_H3ZP6QCL_START
ICE via FRED: "you are not authorized or permitted to publish, distribute or otherwise furnish Top Level Data to any third-party"
DATA_H3ZP6QCL_END

**Why it happens:**
Every tutorial and hobby project uses these endpoints, and nothing fails at the start.

**How to avoid:**
- P1: record a per-source entry (terms link, date read, what is stored, what is served) and have the owner accept or reject each. This is not legal advice; the terms should be read in full.
- Keep the service private: bind to localhost, require an API key for any other exposure.
- Put each source behind an adapter with an enable flag, so a source can be removed without touching scoring.
- Separate "raw value" from "score" in API serialization, so licensed raw values can be withheld.
- Design and test the composite with one indicator disabled. Put/call is the one most likely to be dropped.
- Do not plan on rotating user agents or proxies to get past blocks. A block is a signal to stop or change source.

**Warning signs:**
HTTP 401/403/418/429/451 responses; a plan that mentions "spoof headers"; a public URL for the dashboard.

**Phase to address:** P1 (decision), P5 (exposure controls).

---

### Pitfall 2: Treating the Yahoo endpoint as a stable API

**What goes wrong:**
Requests start failing or changing shape without notice. A 429 gets read as "no data" or "delisted", and breadth is computed on a partial universe.

**Why it happens:**
The interface is unofficial. Rate limits are undocumented.
- [observed] A plain `curl` request to the chart endpoint got `429 Edge: Too Many Requests` on the first try; the same request with a browser-like User-Agent got 200. So a 429 does not always mean the request rate was too high.
- [LOW] yfinance users report 429s after several hundred to about 950 tickers in a loop, and libraries that swallow 429s and return empty frames.
- [observed] Class shares use a dash: `BRK-B` works, `BRK.B` returns 404 "symbol may be delisted".

**How to avoid:**
- One Yahoo adapter with a single shared rate limiter, jittered exponential backoff, and a circuit breaker.
- Classify outcomes explicitly: ok, rate-limited, blocked, not found, empty, schema changed. Never turn an error into an empty series.
- Never poll 500 constituents intraday. At a 1-minute interval that is about 195,000 requests per session (500 x 390); at 5 minutes about 39,000. Fetch constituents once per day after the close, and poll only the index-level symbols (`^GSPC`, `^VIX`, `TLT`, and `HYG`/`LQD` if used) intraday.
- Require minimum coverage (for example 98% of constituents with a bar for that date) before publishing strength or breadth. Store the count used.
- Validate the response schema and pin the `yfinance` version if used.
- Save raw responses or parsed bars, so a broken source does not erase history.
- Name the fallback per symbol in P1 and actually exercise it in a test. An untested fallback is not a fallback.

**Warning signs:**
Constituent count drifting down; many "delisted" messages in one run; NaN columns; backfill that succeeds on one day and fails on the next.

**Phase to address:** P2.

---

### Pitfall 3: Showing stale data as live

**What goes wrong:**
The API returns HTTP 200, a fresh `timestamp` and `live`, but one or more inputs are hours or days old. This breaks the core value (a trustworthy reading).

**Why it happens:**
Code stamps readings with fetch time, forward-fills gaps silently, and treats a successful request as fresh data.
- [observed] At 19:23 ET on 2026-12-16, Yahoo had `^GSPC` 1-minute bars through 15:59 (about 6969.90), but its quote metadata still showed the 12-15 close (6893.46) and the 12-16 daily bar was null. `TLT`, `^VIX` and `AAPL` showed 12-16. A naive "last non-null close" would have silently mixed days in the momentum and safe-haven scores.

**How to avoid:**
- Store `observed_at` (market time of the data) separately from `fetched_at`. Never substitute one for the other.
- Give each component `as_of`, `source`, `status` (live, eod, lagged, stale, missing) and a maximum age suited to its cadence.
- The composite status is the worst of its parts. Expose `as_of` of the oldest input.
- Limit carry-forward (for example 2 sessions). Beyond that mark the component missing. Decide in P1 whether the composite is then withheld or averaged over the remaining six with `incomplete: true` and a count.
- Align inputs on session date before computing any spread or ratio. Refuse to compute across different dates, except for declared lags.
- Make `/health` fail on data age, not on process liveness, and monitor it externally.

**Warning signs:**
A score that does not move during an open session; identical values on consecutive days; `last_update` advancing while raw values stay fixed.

**Phase to address:** P1 (schema), P2 (detection), P5 (API contract).

---

### Pitfall 4: Losing FRED history, or assuming FRED is current

**What goes wrong:**
The junk bond indicator has too little history to normalize, or uses a value that did not exist yet on the scored date.

**Why it happens:**
- [MEDIUM] Since April 2026 FRED serves only 3 years of ICE BofA series. [observed] `BAMLH0A0HYM2` and `BAMLC0A0CM` CSVs start 2023-12-18. That is about 756 observations: exactly a 504-day window plus a 252-day backfill, with no margin, and the start moves forward daily.
- [MEDIUM] Values appear the next morning. [observed] The 12-15 value was posted 12-16 at 9:27 CST.
- [LOW] The series can include weekend month-end observations.
- FRED marks holidays and gaps in ways that differ by access method (empty or "."). [unverified]

**How to avoid:**
- Download and archive both series on the first day of work, then append only. Never re-sync by overwriting with the shorter window.
- Treat the spread as a declared one-day lag: score date D uses the latest value published by the time D is finalized. Apply the same rule in the backfill.
- Drop non-NYSE dates when aligning.
- Do not splice OAS with an `HYG`/`LQD` proxy in one series. The proxy is a price ratio, not a spread, and also moves with interest-rate duration [unverified]. If it is the fallback, compute and normalize it as its own series and flag which method produced each score.

**Warning signs:**
Junk score flat for days; a jump on the day the source switched; earliest stored date advancing.

**Phase to address:** P1 (archive immediately), P2, P3.

---

### Pitfall 5: Under-estimating how much history is needed

**What goes wrong:**
The first months of the backfill are scored on short windows, or are NaN, or the window quietly shrinks and early scores are not comparable to later ones.

**Why it happens:**
Warm-up periods stack. Output days + normalization window + indicator lookback:

| Case | Trading days needed |
|------|---------------------|
| 252 backfill + 252 window + 252 (52-week high/low) | about 756 (3 years) |
| 252 backfill + 504 window + 252 | about 1,008 (4 years) |

The 2-year Yahoo test recorded in PROJECT.md is not enough. [observed] `range=5y` returns about 1,254 daily bars.

**How to avoid:**
Compute required depth from configuration and fetch that plus a margin. Enforce a minimum number of observations; emit no score below it.

**Warning signs:**
Extreme scores clustered at the start of history; `rolling(..., min_periods=1)` in the code.

**Phase to address:** P1 (depth budget), P4.

---

### Pitfall 6: Survivorship bias in strength and breadth

**What goes wrong:**
The backfill uses today's S&P 500 members for past dates. Companies that fell out are missing and recent strong entrants are included, so past new highs and breadth look better than they were. Current scores are then ranked against a flattered history and read too fearful.

**Why it happens:**
The current list is easy to get; point-in-time membership and delisted price histories are not. Yahoo often has nothing for delisted names [unverified].

**How to avoid:**
- For v1, using current members is acceptable only if it is documented and each row records `universe_version`. Do not claim the history is point-in-time.
- Better: rebuild membership by date from a maintained constituents dataset (GitHub projects such as `hanshof/sp500_constituents`, or the `index-constitution` package) [LOW], and report per-date price coverage.
- From launch, snapshot membership daily so the bias stops growing.
- Never recompute old days with a newer list without bumping the methodology version.
- Handle renames and ticker reuse explicitly.
- Express highs-lows and up-down volume as ratios of the names counted, not raw counts, so universe size changes do not shift the scale.
- For names with less than 252 bars (new listings, spin-offs), exclude them from the 52-week count instead of counting every new extreme.
- Choose and document intraday high/low versus closing high/low.

**Warning signs:**
Backfilled breadth averaging well above live breadth; universe count below 500 on old dates.

**Phase to address:** P3 (definition), P4 (backfill).

---

### Pitfall 7: Mixing adjusted and unadjusted prices

**What goes wrong:**
False new lows, wrong bond returns, or history that changes on every re-download.

**Why it happens:**
- Adjustment is applied backward, so each new dividend or split changes earlier adjusted prices [MEDIUM]. Appending new bars to a stored adjusted series creates a seam; after a split this looks like a crash.
- [observed] `TLT` five years ago: close 150.83, adjusted close 125.52, a 17% gap from dividends.
- [observed] Using raw instead of adjusted `TLT` changed the safe-haven score by 0.6 points on average and 6 points at most over the last 252 days. Small on average, so it is easy to miss.
- The chart endpoint's `close` and `adjclose` are different series, and libraries differ in which one they return by default.

**How to avoid:**
- State the rule per indicator: total return (adjusted) for the 20-day stock-bond comparison; one consistent basis for 52-week highs and lows.
- `^GSPC` is a price index while adjusted `TLT` includes income. Document this, or use a total-return stock series.
- For constituents, refetch the whole lookback window each day, or detect split and dividend events and refetch those names. Never append adjusted bars blindly.
- Store raw close, adjusted close, events and `fetched_at`.

**Warning signs:**
A stock with a one-day move near -50% or -90%; recomputing yesterday gives a different score; monthly blips on `TLT` distribution dates.

**Phase to address:** P2 (storage), P3.

---

### Pitfall 8: McClellan Summation depends on where you started

**What goes wrong:**
The summation is a running total, so backfill, restart and recompute give different levels for the same date. A gap or a partial-universe day stays in the total forever.

**Why it happens:**
The textbook recipe seeds the total with the first oscillator value. [MEDIUM] Conventions also differ on the neutral level (0 or +1000) and on ratio adjustment.

**How to avoid:**
Do not accumulate. With the oscillator defined as EMA10% minus EMA5% of ratio-adjusted net up-volume, the running sum reduces algebraically to a closed form:

`summation(t) = 19 * EMA5%(t) - 9 * EMA10%(t) + C`

where `C` is the chosen neutral level (0 or 1000). It follows from `x(t) - EMA(t) = ((1-a)/a) * (EMA(t) - EMA(t-1))`.

[observed] On synthetic data, cumulative sums begun at four different dates ended between -3480 and -1683; the closed form gave 311.49 for all four.

- Warm up both averages for at least 150 sessions before the first value used.
- Use `x = (up_volume - down_volume) / (up_volume + down_volume) * 1000`.
- This equals McClellan's volume method only for the S&P 500 universe; it will not match published NYSE `$NYSI` levels. Do not validate by level against them.
- Normalize against its own trailing history, not fixed thresholds such as -500/+500, which belong to other series.

**Warning signs:**
Value changes after a restart or re-run; a long one-way drift; `cumsum` in the breadth code.

**Phase to address:** P3, with a start-date invariance test.

---

### Pitfall 9: Assuming the close is final at 16:00 ET

**What goes wrong:**
The "EOD" reading is computed from incomplete inputs, stored as history, and never corrected.

**Why it happens:**
Inputs finish at different times.
- `^VIX` updates until 16:15 [observed metadata].
- FRED spreads arrive the next morning (Pitfall 4).
- [observed] The Cboe daily put/call file for 12-16 returned 403 at about 19:23 ET, while earlier dates returned 200. It may not have been published yet; the publication time needs measuring.
- Yahoo daily bars can lag (Pitfall 3).
- Put/call is a daily figure, so during the session it is yesterday's.

**How to avoid:**
- States: `intraday`, `eod_preliminary`, `eod_final`.
- Run a finalization job the next morning and upsert by session date. Retry until inputs carry the right date.
- In the API, say which components are intraday and which are prior-day. A "live" composite here moves only on momentum, VIX, safe haven and (with a proxy) junk.
- Trigger finalization on data arrival, with a deadline, not on a fixed clock time alone.

**Warning signs:**
History row for D differs from a recompute on D+1.

**Phase to address:** P1 (state model), P5.

---

### Pitfall 10: Market calendar, holidays and early closes

**What goes wrong:**
The scheduler polls on holidays, marks holiday data as a new session, reports `live` after a 13:00 close, or fails around DST.

**Why it happens:**
"Weekdays 9:30 to 16:00" hardcoded; server in UTC.
- [MEDIUM] Upcoming: 2026-12-24 closes at 13:00 ET; 2026-12-25 and 2027-01-01 closed; 2027-11-26 early close; 2027-12-24 is a full holiday, not an early close.
- Unscheduled closures happen, such as 2025-01-09 (national day of mourning) [MEDIUM].
- [observed] Yahoo `^VIX` has 51 dates in 5 years that `^GSPC` does not, including holidays. Some carry real values (2026-05-25, 2026-09-07, 2026-11-26). Rolling on rows without filtering shifts the 50-day average.

**How to avoid:**
- Use an exchange calendar library (`exchange_calendars` or `pandas_market_calendars`, XNYS), in `America/New_York`, and keep it updated. Test that it knows 2025-01-09 and the dates above.
- Filter every series to NYSE sessions before rolling calculations.
- Allow a manual closure override.
- Do not infer "holiday" from missing data, or the reverse, without the calendar.
- Comparisons (1 week, 1 month, 1 year ago) need one documented rule: nearest session on or before the target date.

**Warning signs:**
History rows on weekends or holidays; flat intraday readings on an early-close afternoon.

**Phase to address:** P2, tested again in P5.

---

### Pitfall 11: Look-ahead in the backfill

**What goes wrong:**
Historical scores use information that did not exist then. History looks smoother and more accurate than live output, and a visible seam appears at launch.

**Why it happens:**
Full-sample mean, standard deviation or rank; centered windows; current constituents; later adjustments; same-day FRED values; tuning parameters on the dates then used to judge them.
- [observed] For momentum over the last 252 days, ranking against the full 5-year sample instead of the trailing 252 days moved the score by 8.5 points on average and 19.5 at most.

**How to avoid:**
- One scoring function `score(as_of_date)` used by both backfill and live, which receives only data available at that time.
- Test: truncate all inputs after D and recompute; the score for D must not change.
- Label backfilled rows (`origin = backfill`) and state their known biases on the methodology page.
- Tune against CNN on one period and report the gap on a held-out period.

**Warning signs:**
Backfill and live use different code paths; adding recent data changes old scores.

**Phase to address:** P3 (function design), P4.

---

### Pitfall 12: Choosing z-score or percentile without seeing how they differ

**What goes wrong:**
Zones flip depending on a choice made casually. Scores pin at 0 or 100, or the CNN gap is "fixed" by tweaking the wrong parameter.

**Why it happens:**
The PRD allows either method and either window. They are not interchangeable. [observed] Trailing windows, z clipped at plus or minus 2, last 252 sessions:

| Indicator | z vs percentile, mean / max points | Days at or beyond 2 or 98 (of 252), percentile vs z (252 window) |
|-----------|-----------------------------------|------------------------------------------------------------------|
| Momentum | 7.3 / 16.8 | 8 vs 20 |
| VIX vs 50-day | 8.6 / 18.1 | 4 vs 10 |
| Safe haven | 7.6 / 16.9 | 15 vs 22 |

Window length (252 vs 504) alone moved momentum by up to 18 points.

**How it behaves:**
- Percentile is bounded and robust to fat tails, but ignores magnitude: beyond the window's extreme nothing changes, and scores are uniform by construction.
- Clipped z keeps magnitude but saturates, is distorted by VIX spikes, and the clip width is a hidden tuning parameter.
- Both re-center on recent history, so a long calm or a long bear market reads as "neutral".

**How to avoid:**
- Make method, window and clip explicit configuration, stored with each score as `methodology_version`.
- Pick by comparing all variants against CNN per component, not only on the composite, where errors cancel.
- Decide what "deviation" centers on. For spreads and ratios, scoring distance from zero and scoring distance from the trailing mean give different answers.
- Fix direction in one table and test each indicator with a known greed and fear case. The PRD's "invert" wording for safe haven and junk invites a double inversion.

**Warning signs:**
Frequent 0 or 100; a component negatively correlated with CNN's (inversion bug).

**Phase to address:** P3, tuned in P4.

---

### Pitfall 13: Depending on a put/call source that stopped years ago or is not licensed

**What goes wrong:**
The indicator is built on a file that downloads successfully but is years old.

**Why it happens:**
- [observed] Cboe's `equitypc.csv` returns 200 and ends on 2019-10-04.
- [observed] Cboe's daily JSON files (`cdn.cboe.com/data/us/options/market_statistics/daily/YYYY-MM-DD_daily_options`) answered for 2019-10-07 onward, one file per date, including `EQUITY PUT/CALL RATIO`. This answers the history-depth question technically. It is not a documented API and the terms in Pitfall 1 apply.
- [observed] Holidays and unpublished dates return 403, the same code as a block.
- Equity, total and index ratios are different series; aggregators mix them. CNN's exact choice was not confirmed (CNN page returned HTTP 451).

**How to avoid:**
Owner decision first (Pitfall 1). If used: fetch once per day, throttle the backfill, check the date and field name, use the calendar to interpret 403, require 5 real sessions for the average, and keep six-indicator mode working.

**Warning signs:**
Put/call value unchanged for days; 403 on a known trading day.

**Phase to address:** P1 (spike, blocking), P2.

---

### Pitfall 14: Tuning to CNN as if it should match

**What goes wrong:**
Parameters are bent until the composite agrees with CNN, hiding that the inputs differ. The comparison feed then breaks and takes something else with it.

**Why it happens:**
CNN does not publish its scaling; this project uses S&P 500 breadth, not NYSE. The PRD's 22.51 vs 22.54 check only confirms averaging. CNN blocks default clients (Pitfall 1).

**How to avoid:**
- Set a tolerance before tuning (for example mean absolute error per component and zone agreement rate).
- Report the structural gap for strength and breadth; do not tune it away.
- CNN data is a test input only, never a runtime dependency or fallback. Manual periodic capture is enough.

**Warning signs:**
Per-indicator windows and clips that only make sense as curve fitting; API failing because CNN is unreachable.

**Phase to address:** P4.

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Store only final scores | Small schema | Cannot recompute after a method change | Never |
| No `methodology_version` | Less code | History mixes methods invisibly | Never |
| Current S&P 500 list for backfill | Days of work saved | Biased history | v1, if documented and labeled |
| Hardcoded holiday list | No dependency | Breaks each year and on ad hoc closures | Never |
| `ffill()` with no limit | No NaN errors | Stale data presented as current | Never |
| Scheduler inside the web process | Simple deploy | Duplicate jobs with more than one worker | Acceptable with exactly one worker, enforced |
| Mock-only source tests | Fast CI | Schema changes found in production | Acceptable if a separate scheduled live check exists |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Yahoo chart | Trusting the last daily bar | Check its date and nulls; today's bar can be null or partial |
| Yahoo symbols | `BRK.B`, `BF.B` | Map to `BRK-B`, `BF-B` |
| Yahoo `^VIX` | Joining by row or raw timestamp (its bars are stamped 03:00 ET, stocks 09:30) | Join on New York session date |
| FRED | Overwriting the local archive with each pull | Upsert and keep older rows |
| FRED API key | Key in logged URLs | Redact query strings in logs |
| Cboe daily files | Treating 403 as "no data" | Interpret with calendar and publication time |
| S&P 500 list | Scraping a web table with no sanity check | Reject updates with count outside about 495 to 510 or large one-day churn |

## Performance Traps

Scale here is one user; the limits are source quotas and a 1 to 2 GB VPS.

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Per-tick constituent fetch | 429s, overlapping jobs | Daily batch only | Immediately at 1 to 5 minute refresh |
| Recomputing all history each refresh | CPU spikes, slow API | Incremental daily compute, full recompute on demand | Grows with history |
| Fetching inside API requests | Slow or failing `/current` | API reads stored snapshots only | First source outage |
| Overlapping or missed scheduler runs | Duplicate rows, silent gaps | One instance per job, coalesce, unique key on session date | Slow source, reboot |
| SQLite without WAL and busy timeout | `database is locked` | WAL, short transactions, one writer | Backfill running beside the API |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Docker `-p 8000:8000` on the VPS | Publicly reachable and can bypass `ufw` [unverified] | Publish as `127.0.0.1:8000:8000` |
| Public unauthenticated raw values or export | Redistribution of licensed data | API key or private network; withhold licensed raw fields |
| Secrets in image, repo or logs | Key leak | Environment file outside the repo, redacted logs |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| "Live" badge on mostly prior-day inputs | False confidence | Show `as_of` and status per component |
| Looks like CNN's index | Branding risk and confusion | Own name, independent-calculation label |
| Undefined zone boundaries (24.5) | Clients disagree on the zone | Return `zone` from the server with one rule, for example `<25`, `<45`, `<=55`, `<=75`, else Extreme Greed, applied to the one-decimal score; document it |
| Python `round()` for display | Rounds half to even | Use `Decimal` with an explicit mode |
| Year-ago comparison against backfill | Mixes biased and live data silently | Mark backfilled points on the chart |

## "Looks Done But Isn't" Checklist

- [ ] **Freshness:** block Yahoo in a test; `/current` keeps serving, says stale, and `/health` fails.
- [ ] **Date alignment:** feed `^GSPC` one day behind `TLT`; no cross-date spread is produced.
- [ ] **Look-ahead:** truncating inputs after D leaves the score for D unchanged.
- [ ] **McClellan:** two different start dates give the same value after warm-up.
- [ ] **Coverage:** drop 10% of constituents; strength and breadth are withheld or flagged.
- [ ] **Split:** a simulated 2:1 split creates no false new low.
- [ ] **Calendar:** 2026-12-24 shows EOD after 13:00 ET; 2026-12-25 adds no row.
- [ ] **Direction:** each indicator has a greed case and a fear case test.
- [ ] **Restart:** reboot mid-session and after a missed close; gaps are filled, no duplicates.
- [ ] **Degraded mode:** the composite works with put/call disabled and reports the count.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Source blocked or changed | MEDIUM to HIGH | Disable adapter, serve flagged values, switch fallback, backfill the gap |
| Lost FRED history | HIGH | Cannot be refetched from FRED beyond 3 years; license or accept the gap |
| Method or look-ahead bug | LOW with raw inputs stored, HIGH without | Fix, bump version, recompute |
| Adjustment seam | LOW | Refetch full windows, recompute |
| Stale data served as live | MEDIUM | Flag affected rows, tell consumers, add age check |
| Summation drift | LOW | Replace with closed form, recompute |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| 1 Terms of use | P1, P5 | Signed-off source table; non-localhost requires key |
| 2 Yahoo breakage | P2 | Fault-injection tests; coverage threshold |
| 3 Stale as live | P1, P2, P5 | Stale-source test |
| 4 FRED history and lag | P1, P3 | Archive exists; lag applied in backfill |
| 5 History depth | P1, P4 | No score below minimum observations |
| 6 Survivorship | P3, P4 | Universe version stored; bias documented |
| 7 Adjusted prices | P2, P3 | Split test |
| 8 McClellan start | P3 | Start-date invariance test |
| 9 EOD finality | P1, P5 | Next-day finalize job |
| 10 Calendar | P2, P5 | Holiday and early-close tests |
| 11 Look-ahead | P3, P4 | Truncation test |
| 12 Normalization | P3, P4 | Variant comparison report |
| 13 Put/call source | P1, P2 | Spike result and owner decision |
| 14 CNN tuning | P4 | Tolerance set in advance; holdout result |

**Needs deeper phase research:** P1 (put/call permission or alternative, Yahoo fallbacks, constituents source), P3/P4 (normalization variants, point-in-time membership). P6 and P7 are standard.

## Open Gaps

- No fallback source for Yahoo index or constituent prices was tested.
- Yahoo behavior for a full 500-ticker daily batch was not load-tested.
- Publication time of the Cboe daily file is unmeasured.
- CNN's methodology page and terms could not be retrieved (HTTP 451).
- S&P index data licensing for personal use was not resolved.
- The z-score/percentile and safe-haven figures come from one 5-year Yahoo sample and are not compared with CNN.

## Sources

- Yahoo Terms of Service: https://legal.yahoo.com/us/en/yahoo/terms/otos/index.html (first 100,000 characters read)
- Cboe terms: https://www.cboe.com/terms
- Cboe legacy CSV: https://cdn.cboe.com/resources/options/volume_and_call_put_ratios/equitypc.csv
- Cboe daily statistics: https://www.cboe.com/us/options/market_statistics/daily/
- FRED series: https://fred.stlouisfed.org/series/BAMLH0A0HYM2
- FRED API terms: https://fred.stlouisfed.org/docs/api/terms_of_use.html
- NYSE 2026-2028 calendar: https://ir.theice.com/press/news-details/2025/NYSE-Group-Announces-2026-2027-and-2028-Holiday-and-Early-Closings-Calendar/default.aspx
- NYSE 2025-01-09 closure: https://ir.theice.com/press/news-details/2024/The-New-York-Stock-Exchange-Will-Close-Markets-on-January-9-to-Honor-the-Passing-of-Former-President-Jimmy-Carter-on-National-Day-of-Mourning/default.aspx
- yfinance rate limiting: https://github.com/ranaroussi/yfinance/issues/2128 and https://github.com/ranaroussi/yfinance/issues/2125
- 429 read as delisted: https://github.com/TauricResearch/TradingAgents/issues/1386
- yfinance price adjustment: https://ranaroussi.github.io/yfinance/advanced/price_adjustment.html
- McClellan Summation: https://chartschool.stockcharts.com/table-of-contents/market-indicators/mcclellan-summation-index
- McClellan volume version: https://www.mcoscillator.com/learning_center/weekly_chart/a_subtle_message_in_the_volume_summation_index/
- Historical constituents: https://github.com/hanshof/sp500_constituents , https://pypi.org/project/index-constitution/

---
*Pitfalls research for: self-hosted market sentiment index service*
*Researched: 2026-12-16*
