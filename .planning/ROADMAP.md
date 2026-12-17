# Roadmap: Fear & Greed Index Service

## Overview

The build starts with what the owner needs most: a program asks the API for the index and gets a stored, scored answer. Phase 1 delivers that answer from the five indicators that use single-series sources (Yahoo, Cboe, FRED), which is the minimum the 5-of-7 composite rule allows, and starts the FRED archive while its rolling three-year window can still be captured. Phase 2 adds a year of backfilled daily history and lets the owner change the scoring method and re-score the past. Phase 3 puts the service on the VPS to run by itself: live during market hours, End-of-Day otherwise, honest about stale data, and recovering after a reboot. Phase 4 adds the two indicators computed from S&P 500 stocks so all seven count, opens each component up for inspection, and measures the result against CNN. Phase 5 gives the owner a dashboard over the finished API.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Current Reading API** - Programs get a scored composite from five indicators; the FRED archive starts
- [ ] **Phase 2: Daily History and Re-scoring** - A year of backfilled daily readings as JSON or CSV, re-scorable after a method change
- [ ] **Phase 3: Unattended Live Operation** - Runs on the VPS, refreshes in market hours, settles End-of-Day, reports health and zone changes
- [ ] **Phase 4: Seven Indicators and CNN Comparison** - Strength and breadth from S&P 500 stocks complete the index; components inspectable; gap to CNN measured
- [ ] **Phase 5: Dashboard** - The owner views score, history, components and methodology in a browser

## Phase Details

### Phase 1: Current Reading API
**Goal**: Other programs can get a current, scored composite reading from `/api/v1/current`, built from the five indicators that use Yahoo, Cboe and FRED data
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: DATA-01, DATA-03, DATA-04, DATA-05, SCOR-02, SCOR-03, API-01, API-05, OPER-05
**Success Criteria** (what must be TRUE):
  1. A program calling `GET /api/v1/current` gets the composite to one decimal place, its zone, a timestamp, the live/EOD mode, staleness, and seven component entries with raw values: market momentum, market volatility, safe haven demand, put and call options and junk bond demand are scored, the two breadth components are shown as not yet available, and the count reads 5 of 7
  2. Each of the five scores is 0–100 with higher meaning greed; the composite is their equal-weighted mean and is not published when fewer than 5 of 7 components are available; scores of exactly 25.0, 45.0, 55.0 and 75.0 fall in Fear, Neutral, Greed and Extreme Greed
  3. Raw inputs from Yahoo (S&P 500, VIX, TLT, HYG and LQD, daily and current), Cboe (equity put/call ratio) and FRED (high-yield and investment-grade spreads) are stored with their observation dates next to the scores and calculation time; FRED's full three-year window is stored on the first fetch, and a later fetch adds new days without removing older ones
  4. With every data provider unreachable, `GET /api/v1/current` still answers immediately from the stored reading
  5. The service listens on localhost unless configured otherwise, takes keys such as the FRED key only from environment variables, and refuses requests without the API key when one is configured
  6. A short test run from the VPS records whether Yahoo answers requests from its address or blocks them
**Plans**: TBD

### Phase 2: Daily History and Re-scoring
**Goal**: From first deployment, programs can get at least a year of daily readings, and the owner can change the scoring method and re-score past days
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: HIST-01, HIST-02, SCOR-04, SCOR-06, API-02, API-06
**Success Criteria** (what must be TRUE):
  1. On a fresh install, `GET /api/v1/history?from=&to=` returns at least one year of daily readings, each marked as backfilled
  2. A backfilled day's reading uses only data that was available on that day: adding later data does not change it
  3. User can get the same history as JSON or as CSV
  4. User can set the normalization method (percentile or clipped z-score) and window (default 252 sessions), run one command, and see past days re-scored from stored data; every stored score shows the method version that produced it
  5. No refresh, re-score or restart deletes daily readings, so every stored day stays available through `/api/v1/history` for at least two years
**Plans**: TBD

### Phase 3: Unattended Live Operation
**Goal**: The service runs on the VPS by itself, keeps the reading current during market hours, settles to a final End-of-Day reading after the close, and says when its data is stale or failing
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: DATA-06, OPER-01, OPER-02, OPER-03, OPER-04, API-04, ALRT-01
**Success Criteria** (what must be TRUE):
  1. During market hours `GET /api/v1/current` is marked live and changes as the S&P 500, VIX and ETF inputs refresh at the configured interval (1–5 minutes); put/call and spreads update once a day
  2. Outside market hours, including weekends, holidays and early-close days, `GET /api/v1/current` returns the last End-of-Day reading marked as EOD; when late daily data arrives, that day's reading is updated and changes from preliminary to final
  3. A failed or empty download is recorded as a failure, never stored as a value; the last good value is carried forward and flagged up to the configured limit (default 3 sessions beyond the normal delay); `GET /api/v1/health` shows each source's status, the last successful update and the live/EOD mode, and reports failure when data is too old
  4. After a VPS reboot or a period offline, the service restarts by itself under systemd or Docker and fills in readings for the days it missed
  5. A configured webhook is called once when the End-of-Day reading enters a new zone, and not again when the score moves back and forth across that boundary by a small amount
**Plans**: TBD

### Phase 4: Seven Indicators and CNN Comparison
**Goal**: The index is built from all seven indicators, every component can be inspected down to the statistics behind its score, and the owner can measure the gap to CNN
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: DATA-02, SCOR-01, SCOR-05, API-03, COMP-01, COMP-02
**Success Criteria** (what must be TRUE):
  1. `GET /api/v1/current` shows all seven components scored 0–100 with higher meaning greed, now including stock price strength (52-week highs minus lows) and stock price breadth (McClellan Volume Summation) computed from S&P 500 constituents and updated daily; the past year of history is re-scored to include them
  2. For any stored day, the user can see which S&P 500 constituent list was used for strength and breadth
  3. `GET /api/v1/components` returns each component's raw value, score, as-of date, source and status, with the window and statistics behind its score
  4. User can import CNN reference values from a CSV file; they never appear in any API response and never change a score
  5. User can run a report of the gap to CNN for each component and for the composite, showing average error, correlation and zone agreement
**Plans**: TBD

### Phase 5: Dashboard
**Goal**: The owner can see the current reading, its history and its components in a browser, and read how every score is calculated
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: DASH-01, DASH-02, DASH-03, DASH-04, DASH-05, DASH-06, DASH-07
**Success Criteria** (what must be TRUE):
  1. User sees the current score, its color-coded zone, whether it is live or End-of-Day, and how it compares with the previous day, one week, one month and one year ago
  2. User sees a history chart covering at least one year and can overlay the S&P 500 on it
  3. User sees each component's score, raw value and staleness
  4. User can download history as CSV or JSON from the dashboard
  5. User can read the methodology, the known differences from CNN, and a statement that this is an independent calculation, not affiliated with CNN
**Plans**: TBD
**UI hint**: yes

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Current Reading API | 0/TBD | Not started | - |
| 2. Daily History and Re-scoring | 0/TBD | Not started | - |
| 3. Unattended Live Operation | 0/TBD | Not started | - |
| 4. Seven Indicators and CNN Comparison | 0/TBD | Not started | - |
| 5. Dashboard | 0/TBD | Not started | - |
