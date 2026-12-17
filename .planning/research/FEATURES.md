# Feature Research

**Domain:** Self-hosted market sentiment index service (Fear & Greed style), API first, one owner
**Researched:** 2026-12-16
**Confidence:** LOW for external facts, MEDIUM for the categorisation

**How to read the confidence:** the project's confidence seam rates every web search and web fetch result LOW. Claims marked "(read)" were taken from the named page or source file itself; "(search)" means a search summary only. Categories, complexity and priorities are engineering judgement, not sourced fact.

## Points that affect requirements

1. **CNN comparison has a terms problem.** CNN publishes no official API. An older version of its terms bars robots and data-extraction tools and bars using content to build a database (search). Treat automated CNN access as not permitted until the current terms are read in a browser. See "Comparing against CNN".
2. **CNN's history holds component raw values, not component scores.** The 0-100 score is given per component for the current reading only; history points carry a raw value and a zone rating (read, third-party client source). Numeric component comparison therefore needs a daily snapshot. Whether a dated request returns past component scores was not tested.
3. **The one-year backfill needs far more than one year of raw data.** Output days (252) + normalisation window (252 or 504) + indicator lookback (up to 252 for 52-week highs/lows) is about 3 to 4 years. The PROJECT.md test saw about 2 years from Yahoo, and FRED's ICE BofA spread series keeps only 3 years since April 2026 (search, quoting the FRED notice). A 504-day window with FRED OAS leaves no margin for a full-year backfill.
4. **A "live" reading is partly yesterday's data.** Put/call and FRED spreads are daily series. Every component needs its own as-of time, or the API overstates freshness.
5. **The PRD zone edges leave gaps for decimal scores.** See "Zone boundaries".

## Feature Landscape

### Table Stakes (Users Expect These)

For an API-first tool the "user" is mostly another program. It expects a stable contract and to be told when the data is not good.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| **API: current reading** (score, zone, as-of, live/EOD) | Every index service has it; it is the core value | LOW | Return both a machine key (`extreme_fear`) and a label. Numbers as numbers (alternative.me returns strings (read); do not copy that) |
| **API: comparisons** (previous close, 1 week, 1 month, 1 year) | CNN's page and payload carry all four (read) | LOW | Define as trading-day lookbacks. Return the score and the date actually used; `null` if no history |
| **API: history** with date range | alternative.me has `limit`, CoinMarketCap `start`/`limit` (read/search) | LOW | `from`, `to`, `limit`; ISO dates; ascending order; one row per trading day |
| **API: components** (raw value, score, as-of, source, status) | Explaining the composite is the point of a seven-part index | MEDIUM | Include units and direction ("higher raw = fear") |
| **API: health** | Needed to run unattended | MEDIUM | Last successful refresh, per-source last success and error, age of newest reading. Distinguish process alive from data fresh |
| **Freshness and completeness flags** | Without them a consumer acts on old data unknowingly | MEDIUM | `stale`, `components_available` out of 7, per-component `status` (`ok`, `carried_forward`, `missing`) |
| **Stable, documented contract** | Other programs break on silent schema changes | LOW | `/api/v1`, OpenAPI schema, additive changes only, one error format, UTC ISO 8601 |
| **Serve last good reading during outages** | Core value: "always get a current, trustworthy reading" | MEDIUM | API reads only from the database, never fetches upstream during a request. 503 only when no reading exists at all |
| **Trading calendar** (holidays, early closes, time zone) | Live/EOD is wrong without it | MEDIUM | Use a maintained calendar library, not weekday checks |
| **Scheduled refresh** | Already required | MEDIUM | Interval configurable, but each source needs its own cadence; daily series and 500-stock downloads must not run every minute |
| **Persistence of raw inputs and scores** | Required; basis for history, audit and recompute | MEDIUM | Unique per date; idempotent writes |
| **Backfill of at least 1 year** | History and comparisons must work on day one | HIGH | No look-ahead: each day scored only with data available then. See point 3 |
| **Methodology page or endpoint** | Own method must be checkable | LOW | Formula, window, direction, source per indicator, known differences from CNN |
| **Dashboard: score, zone, live/EOD, comparisons** | Standard on every sentiment page | LOW | Server-rendered or one static page reading the same public API |
| **Dashboard: history chart** with zone bands and range selector | Standard (CNN, alternative.me, open-source dashboards) | MEDIUM | 1M/3M/6M/1Y/All is enough |
| **Dashboard: component panel** with raw values and staleness | Standard on CNN's page | LOW | Same data as `/components` |
| **CSV/JSON export** | Already required; alternative.me offers CSV (read) | LOW | `?format=csv` on history; do not build a separate export system |
| **Safe defaults** (localhost bind, optional API key, no keys in code) | Self-hosted on a VPS | LOW | One static key in a header is enough |
| **Disclaimer and independent labelling** | Required by the branding constraint | LOW | On dashboard and methodology page; `source`/`disclaimer` field in API metadata |

### Differentiators (Competitive Advantage)

These are what make an own calculation worth running instead of reading CNN's page.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Methodology version on every stored score** | A consumer can tell a market move from a formula change | LOW | **Build in the first schema.** Hard to add later |
| **Recompute history from stored raw inputs** | Makes tuning safe; history stays on one method | MEDIUM | One CLI command. Scoring must be a pure function of stored inputs |
| **Explain fields per component** (window length, mean, deviation or percentile) | Any score can be reproduced by hand | LOW | Free if scoring returns its intermediates |
| **`backfilled` vs `live_recorded` flag** | Honest history; backfill uses today's S&P 500 membership (survivorship bias) | LOW | One column |
| **CNN comparison report** | Turns "tune against CNN" into numbers | MEDIUM | CLI report, not a public endpoint. See below |
| **S&P 500 overlay on the history chart** | Gives the score context | LOW | Data is already stored |
| **HTTP caching** (`ETag`, `Cache-Control`) | Polling programs get cheap 304s | LOW | Set max-age from the refresh interval |
| **Zone-crossing alerts** (generic webhook only) | Push for consumers that should not poll | MEDIUM | v1.x. Needs de-duplication and hysteresis so a score near 45 does not flap. Fire on EOD only by default |
| **Per-component history charts** | Shows which indicator drove a move | LOW | v1.x |
| **Fallback sources visible per reading** | Shows when a proxy (`HYG`/`LQD`) replaced the primary | MEDIUM | A source switch changes the meaning of the score, so record it and score the proxy against its own history |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Websocket or streaming push | "Real time" | Out of scope; inputs are delayed or daily anyway | Polling with `ETag` |
| Trading signals, forward-return or backtest analytics | Commercial tools offer them | Out of scope; invites reading a measurement as advice | Export CSV and analyse elsewhere |
| Fitted weights or ML model to match CNN | Lowers the error a lot | Breaks equal weighting and explainability; overfits about one year of data | Tune only documented choices (window, normalisation, clipping) |
| Using CNN values as a fallback or blending them in | Keeps the API "up" | No longer independent; terms and branding risk | Serve own last good reading, flagged stale |
| Returning CNN values in the API, dashboard or export | Side-by-side view is attractive | Republishes CNN data | Keep reference values in a private table used only by the report |
| Frequent CNN polling or bot-block evasion | Fresher comparison | Against terms and robots intent; fragile | Daily at most, or manual entry |
| Configurable weights or custom indices per request | Flexibility | Several "scores" with no single history | One versioned method |
| Social, news or survey sentiment inputs | Other indexes use them | Outside the seven-indicator scope; unstable sources | Leave out |
| Intraday history endpoint and full tick retention | Finer charts | Grows storage; intraday values are not comparable across daily inputs | Daily history; keep only recent intraday snapshots |
| User accounts, roles, quotas, billing | SaaS habit | One owner | One optional API key |
| Email alerts via SMTP | Listed in the PRD as an option | Credentials and deliverability upkeep | Webhook to an existing notification service |
| SPA framework with build step | Nicer UI | More to maintain for one viewer | Static HTML plus one chart library |
| Embeds, share images, widgets, translations | Public sites have them | No audience here | None |

## Comparing against CNN

### What is available

| Route | Gives | Limits | Terms position |
|-------|-------|--------|----------------|
| Manual entry (read CNN's page, record 8 numbers) | Composite and 7 component scores for that day | Effort; gaps | Lowest risk |
| Third-party archive such as `whit3rabbit/fear-greed-data` (read) | Daily composite from 2011; CNN-sourced from 2021-02 | No component scores; earlier rows are weak; updated weekdays 23:00 UTC by a third party | No CNN requests, but the repo's MIT licence cannot grant rights to CNN's data |
| Unofficial endpoint `production.dataviz.cnn.io/index/fearandgreed/graphdata[/YYYY-MM-DD]` (read, third-party code) | Current composite, previous close/week/month/year, about 1 year of composite history, current component scores, component raw-value series with ratings | Undocumented; can change or block at any time | Likely contrary to CNN's terms |

The public clients send browser-like headers to get a response (read). Sending them amounts to presenting a script as a browser.

### Terms-of-use findings

- A 2015 version of CNN's terms limits use to personal, non-commercial purposes, bars data mining, robots and similar extraction tools, and says content may not be used to construct any kind of database (search). Personal use does not remove the last two.
- A third-party summary (ToS;DR, captured 2026-02) lists automated spidering or crawling as not allowed (read). It is not CNN's wording.
- The current terms were **not verified**: CNN returned HTTP 451 to this research's fetch tool. `www.cnn.com/robots.txt` blocks many AI and archive crawlers (read). The data endpoint was not called.
- This is not legal advice.

### Recommendation

1. Define the requirement as "compare against CNN reference values", with the **import of a local CSV** as the mandatory path. It works with any route and keeps CNN code out of the service.
2. Tune the composite against a one-time copy of an archive; record component scores by hand on chosen days.
3. If automated fetching is wanted, make it a **separate, opt-in, off-by-default script**, once a day after the close at most, that writes to the private reference table and whose failure affects nothing. This is the owner's decision and should be recorded in PROJECT.md.
4. Never serve CNN values or use them in the live calculation.

### How to measure (in practice)

| Metric | Use |
|--------|-----|
| Mean absolute error and RMSE, in points | Headline gap |
| Mean signed error | Shows a constant bias (too greedy or too fearful) |
| Pearson and Spearman correlation | Whether the two move together |
| Correlation of daily changes | Harder test than levels |
| Zone agreement, and share off by two or more zones | What a consumer actually sees |
| Per-component error | Shows which proxy causes the gap (breadth and strength are expected, being S&P 500 rather than NYSE) |

Compare same-date EOD values only. Tune on one period and report on a later one.

**Calibration point for tolerance:** one public replication (`aurvl/FGIndexEstimator`) reports RMSE about 14 and correlation about 0.50 for an equal-weighted percentile-rank version, and RMSE about 6 for a version fitted to CNN (read; its train/test split is unclear and its method differs from this project). Suggested target, to be confirmed after the first comparison rather than set as a release gate: composite MAE of 10 points or less and correlation of 0.8 or more. These two numbers are judgement, not sourced.

## Zone boundaries

PROJECT.md gives integer ranges, so 24.5 belongs nowhere. One dataset derives CNN bands as `<25`, `25 to <45`, `45 to <55`, `55 to <75`, `>=75` (read), and an open-source dashboard notes CNN's own labels at exact edges may differ slightly.

**Recommendation:** use those half-open intervals on the published one-decimal score. No gaps, simple to test. On the PRD's own integer values it differs only at 55 (Greed here, Neutral in the PRD) and 75 (Extreme Greed here, Greed in the PRD). Needs the owner's confirmation.

## Suggested response shape

```json
{
  "score": 42.3,
  "zone": "fear",
  "mode": "eod",
  "session_date": "2026-12-15",
  "as_of": "2026-12-15T21:00:00Z",
  "stale": false,
  "components_available": 7,
  "methodology_version": "1.0.0",
  "comparisons": {
    "previous_close": {"score": 39.8, "date": "2026-12-14"}
  }
}
```

**Missing-data rule to put in requirements (recommendation):** carry a component's last score forward for a limited number of trading days and flag it; after that drop it and report fewer than 7; below 5 available, do not publish a new composite, keep the last one and set `stale`.

## Feature Dependencies

```
[Trading calendar]
    └──required by──> [Scheduler] [Live/EOD flag] [Comparisons] [Staleness]

[Long raw history (3-4 years)] + [S&P 500 constituent list]
    └──required by──> [Indicator scoring]
                          └──required by──> [Composite + zone]
                                                └──required by──> [Persistence]
                                                                      ├──> [API: current, components]
                                                                      └──> [Backfill]
                                                                              └──> [History, comparisons, chart, export]

[Methodology version] + [Stored raw inputs] ──required by──> [Recompute]
[Recompute] + [CNN reference import] ──required by──> [Comparison report] ──> [Tuning]

[API] ──required by──> [Dashboard]
[Freshness flags] ──required by──> [Health] 
[Stored EOD scores + zone] ──required by──> [Zone alerts]

[Equal weighting / explainability] ──conflicts──> [Fitted model against CNN]
[Independent calculation] ──conflicts──> [CNN as fallback source]
```

### Dependency Notes

- **Backfill requires the scoring to be pure and date-aware:** the same function must score a past day and today.
- **Flags and version belong in the first schema:** adding them later means a migration and unlabelled rows.
- **Comparison requires recompute:** otherwise each tuning change applies only to new days.
- **CNN component snapshots are time-sensitive:** if component-level comparison matters, start recording as soon as scoring exists.
- **Suggested order:** data and history depth, then scoring and storage, then API, then backfill and comparison, then dashboard, then alerts. The API comes before score refinement, per the key decision in PROJECT.md.

## MVP Definition

### Launch With (v1)

- [ ] Seven indicators scored, composite, zone with defined boundaries
- [ ] `/current`, `/history`, `/components`, `/health` with freshness flags and methodology version
- [ ] Storage, trading calendar, scheduler, last-good serving
- [ ] Backfill of 1 year, no look-ahead, flagged as backfilled
- [ ] Recompute command and comparison report from imported CSV
- [ ] Methodology page, disclaimer
- [ ] Dashboard: score, zone, live/EOD, comparisons, chart, components, CSV/JSON export
- [ ] Localhost bind, optional API key, restart on reboot

### Add After Validation (v1.x)

- [ ] Webhook zone alerts: when a consumer needs push instead of polling. **Recommended to keep out of v1**
- [ ] `ETag` caching: if polling load matters (cheap enough to include in v1)
- [ ] S&P 500 overlay and per-component charts: after daily use of the dashboard
- [ ] Opt-in daily CNN fetch script: only if manual entry proves too sparse and the owner accepts the terms risk

### Future Consideration (v2+)

- [ ] NYSE-wide breadth and highs/lows from a better source: only if the comparison shows these cause most of the gap
- [ ] Prometheus metrics: only if monitoring already exists on the VPS
- [ ] Zone statistics (time in zone, distribution): needs years of history

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Current reading API with flags | HIGH | LOW | P1 |
| Scoring + composite | HIGH | HIGH | P1 |
| Components and health API | HIGH | MEDIUM | P1 |
| Last-good serving, calendar | HIGH | MEDIUM | P1 |
| Backfill and history | HIGH | HIGH | P1 |
| Methodology version and recompute | HIGH | MEDIUM | P1 |
| Comparison report (CSV import) | MEDIUM | MEDIUM | P1 (already an active requirement) |
| Dashboard | MEDIUM | MEDIUM | P1 |
| Methodology page | MEDIUM | LOW | P1 |
| `ETag` caching | MEDIUM | LOW | P2 |
| Charts overlay and per component | MEDIUM | LOW | P2 |
| Webhook alerts | MEDIUM | MEDIUM | P2 |
| Opt-in CNN fetch | LOW | LOW | P3 |
| Zone statistics, metrics | LOW | LOW | P3 |

**Priority key:** P1 must have for launch; P2 add when possible; P3 future.

## Competitor Feature Analysis

| Feature | CNN | alternative.me (crypto) | SentiSense (US stocks) | Our Approach |
|---------|-----|-------------------------|------------------------|--------------|
| Official API | None | Free `/fng/`, `limit`, JSON/CSV | Keyed; free 1,000/month | Own `/api/v1`, no quota |
| Components | 7, equal weight, raw series charted | Weighted factors, described on page, not in API | 6 signals in API | 7 with raw value, score and explain fields |
| History | About 1 year in page payload | Full (`limit=0`) | `days=N` | Date range, growing from 1 year |
| Comparisons | Close, week, month, year | Yesterday, week, month | Weekly change | Same four as CNN |
| Freshness signal | Timestamp | Time until next update | Date of last point only | Explicit `as_of`, `mode`, `stale` |
| Method versioning | None seen | None seen | None seen | Versioned and recomputable |

Also seen: commercial dashboards such as SentimenTrader add percentiles, forward-return studies and alerts (search, vendor pages); open-source dashboards over CNN's data add range statistics and heatmaps.

## Open Questions

- What do CNN's current terms say? The owner should read them in a browser before any automated fetch.
- What tolerance against CNN is acceptable? Set it after the first comparison.
- Which programs will consume the API, and do any need alerts or CSV?
- Can Yahoo supply 3 to 4 years for all symbols and S&P 500 stocks? (stack and pitfalls research)
- Free put/call history for the backfill: not covered here.

## Sources

- [whit3rabbit/fear-greed-data](https://github.com/whit3rabbit/fear-greed-data) and its [fetch script](https://raw.githubusercontent.com/whit3rabbit/fear-greed-data/main/scripts/fetch_cnn.py) (read)
- [cnnfag Go client types](https://pkg.go.dev/github.com/wildsurfer/cnn-fear-and-greed-parse/v2) and [source](https://raw.githubusercontent.com/wildsurfer/cnn-fear-and-greed-parse/master/cnnfag.go) (read)
- [tjdwls101010/CNN-Fear-Greed](https://github.com/tjdwls101010/CNN-Fear-Greed), [vterron/fear-and-greed](https://github.com/vterron/fear-and-greed), [JakeLaoyu/fear-greed-index](https://github.com/JakeLaoyu/fear-greed-index) (read)
- [aurvl/FGIndexEstimator](https://github.com/aurvl/FGIndexEstimator) (read)
- [alternative.me Fear and Greed page and API notes](https://alternative.me/crypto/fear-and-greed-index/) (read)
- [SentiSense API article](https://sentisense.ai/blog/fear-and-greed-index-api/) (read, vendor)
- [CNN 2015 Terms of Service](https://edition.cnn.com/2015/01/06/world/terms-service/index.html) (search only), [current terms URL](https://www.cnn.com/terms1) (not readable), [ToS;DR record](https://edit.tosdr.org/documents/186), [robots.txt](https://www.cnn.com/robots.txt) (read)
- [FRED BAMLH0A0HYM2](https://fred.stlouisfed.org/series/BAMLH0A0HYM2/analysis-correlation-spy-vol) (search, 3-year notice)

---
*Feature research for: self-hosted market sentiment index service*
*Researched: 2026-12-16*
