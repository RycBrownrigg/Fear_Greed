# Requirements: Fear & Greed Index Service

**Defined:** 2026-12-17
**Core Value:** Other programs can always get a current, trustworthy reading from the API.

## v1 Requirements

"User" means the owner, or one of the owner's programs calling the API.

### Data Ingestion

- [ ] **DATA-01**: Service collects daily and current values for the S&P 500, VIX, TLT, HYG and LQD from Yahoo
- [ ] **DATA-02**: Service collects price and volume history for the current S&P 500 constituents, and records the constituent list it used
- [ ] **DATA-03**: Service collects the equity put/call ratio from Cboe's daily files
- [ ] **DATA-04**: Service collects high-yield and investment-grade spreads from FRED, keeping observations after they drop out of FRED's three-year window
- [ ] **DATA-05**: Service stores raw inputs with their observation date, alongside scores and calculation time
- [ ] **DATA-06**: A failed or empty download is recorded as a failure and never treated as a value; the last good value is carried forward and flagged, up to a configurable limit (default 3 sessions beyond the normal publication delay)

### Scoring

- [ ] **SCOR-01**: User gets a 0–100 score for each of the seven indicators, with higher always meaning greed
- [ ] **SCOR-02**: User gets a composite that is the equal-weighted mean of the available scores, to one decimal place, published only when at least 5 of 7 are available and showing the count
- [ ] **SCOR-03**: User gets a zone: under 25 Extreme Fear, 25 to under 45 Fear, 45 to under 55 Neutral, 55 to under 75 Greed, 75 and over Extreme Greed
- [ ] **SCOR-04**: User can set the normalization method (percentile or clipped z-score) and window (default 252 sessions); every stored score records the method version used
- [ ] **SCOR-05**: User can see, for each component, the window and statistics behind its score
- [ ] **SCOR-06**: User can re-score past days from stored data with one command after a method change

### History

- [ ] **HIST-01**: User has at least one year of daily scores on first deployment, each calculated only from data available at the time and marked as backfilled
- [ ] **HIST-02**: Service keeps daily readings for at least two years without deleting them

### Refresh and Operation

- [ ] **OPER-01**: During market hours the index, VIX and ETF inputs refresh every 1–5 minutes (configurable); breadth, highs/lows, put/call and spreads update daily
- [ ] **OPER-02**: Outside market hours, including holidays and early closes, the service returns the last End-of-Day reading marked as such
- [ ] **OPER-03**: A day's reading is updated when late daily data arrives, and shows whether it is preliminary or final
- [ ] **OPER-04**: Service runs under systemd or Docker on the VPS, survives reboots and catches up on missed days
- [ ] **OPER-05**: Keys come from environment variables, the service listens on localhost by default, and an optional API key can be required

### API

- [ ] **API-01**: `GET /api/v1/current` returns score, zone, timestamp, live/EOD mode, staleness, and all seven components with raw values
- [ ] **API-02**: `GET /api/v1/history?from=&to=` returns daily readings
- [ ] **API-03**: `GET /api/v1/components` returns each component's raw value, score, as-of date, source and status
- [ ] **API-04**: `GET /api/v1/health` reports last successful update, status per source and live/EOD mode, and signals failure when data is too old
- [ ] **API-05**: API answers from stored readings and never waits on a data provider
- [ ] **API-06**: User can get history as JSON or CSV

### Dashboard

- [ ] **DASH-01**: User can see the current score, color-coded zone, and whether it is live or End-of-Day
- [ ] **DASH-02**: User can see a history chart covering at least one year
- [ ] **DASH-03**: User can see each component's score, raw value and staleness
- [ ] **DASH-04**: User can compare against the previous day, one week, one month and one year ago
- [ ] **DASH-05**: User can download history as CSV or JSON
- [ ] **DASH-06**: User can overlay the S&P 500 on the history chart
- [ ] **DASH-07**: User can read the methodology, known differences from CNN, and a statement that this is an independent calculation

### CNN Comparison

- [ ] **COMP-01**: User can import CNN reference values from a CSV file; they are never served by the API or used in scoring
- [ ] **COMP-02**: User can run a report of the gap per component and for the composite (average error, correlation, zone agreement)

### Alerts

- [ ] **ALRT-01**: User can configure a webhook that is called when the End-of-Day reading enters a new zone, without repeating on small moves across a boundary

## v2 Requirements

- **BRD-01**: Intraday updates for breadth and highs/lows, if a test shows Yahoo tolerates the request volume
- **BRD-02**: NYSE-wide breadth from a better source, if comparison shows the S&P 500 proxy causes most of the gap
- **ALRT-02**: Email alerts
- **CNN-01**: Optional daily fetch of CNN values, subject to reading CNN's current terms

## Out of Scope

| Feature | Reason |
|---------|--------|
| Sub-second or websocket streaming | Polling is enough |
| Trading signals or automated trading | This is a measurement tool |
| Native mobile apps | Web dashboard is enough |
| Commercial redistribution under the "Fear & Greed" name | Legal and branding risk |
| Weights or models fitted to match CNN | Breaks equal weighting and explainability |
| CNN values as a fallback or blended input | The index would no longer be independent |
| User accounts, quotas, billing | One owner |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| DATA-01 | Phase 1 | Pending |
| DATA-02 | Phase 4 | Pending |
| DATA-03 | Phase 1 | Pending |
| DATA-04 | Phase 1 | Pending |
| DATA-05 | Phase 1 | Pending |
| DATA-06 | Phase 3 | Pending |
| SCOR-01 | Phase 4 | Pending |
| SCOR-02 | Phase 1 | Pending |
| SCOR-03 | Phase 1 | Pending |
| SCOR-04 | Phase 2 | Pending |
| SCOR-05 | Phase 4 | Pending |
| SCOR-06 | Phase 2 | Pending |
| HIST-01 | Phase 2 | Pending |
| HIST-02 | Phase 2 | Pending |
| OPER-01 | Phase 3 | Pending |
| OPER-02 | Phase 3 | Pending |
| OPER-03 | Phase 3 | Pending |
| OPER-04 | Phase 3 | Pending |
| OPER-05 | Phase 1 | Pending |
| API-01 | Phase 1 | Pending |
| API-02 | Phase 2 | Pending |
| API-03 | Phase 4 | Pending |
| API-04 | Phase 3 | Pending |
| API-05 | Phase 1 | Pending |
| API-06 | Phase 2 | Pending |
| DASH-01 | Phase 5 | Pending |
| DASH-02 | Phase 5 | Pending |
| DASH-03 | Phase 5 | Pending |
| DASH-04 | Phase 5 | Pending |
| DASH-05 | Phase 5 | Pending |
| DASH-06 | Phase 5 | Pending |
| DASH-07 | Phase 5 | Pending |
| COMP-01 | Phase 4 | Pending |
| COMP-02 | Phase 4 | Pending |
| ALRT-01 | Phase 3 | Pending |

**Coverage:**
- v1 requirements: 35 total
- Mapped to phases: 35
- Unmapped: 0

---
*Requirements defined: 2026-12-17*
*Last updated: 2026-12-17 after roadmap creation*
