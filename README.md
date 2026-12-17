# Fear & Greed Index Service

A personal, self-hosted service that computes an independent market sentiment index from 0 (Extreme Fear) to 100 (Extreme Greed), using the seven indicators behind CNN's Fear & Greed Index. It is designed to serve readings to other programs over a JSON API, with a small web dashboard.

> **Status: planning.** No code has been written yet. Everything below describes what is planned.

This project is not affiliated with CNN or Warner Bros. Discovery, and its scores are its own calculation. It is for personal educational and research use, and is not financial advice.

## Indicators

Each indicator is scored 0–100, and a higher score always means greed. The composite is their equal-weighted average.

| Indicator | Measure | Planned source |
|---|---|---|
| Market momentum | S&P 500 against its 125-day average | Yahoo |
| Stock price strength | New 52-week highs minus lows | S&P 500 stocks, via Yahoo |
| Stock price breadth | McClellan Volume Summation | S&P 500 stocks, via Yahoo |
| Put and call options | 5-day average equity put/call ratio | Cboe |
| Market volatility | VIX against its 50-day average | Yahoo |
| Safe haven demand | 20-day stock return minus bond return | Yahoo |
| Junk bond demand | High-yield against investment-grade spread | FRED |

CNN does not publish its scaling formula, and this service measures breadth on the S&P 500 rather than the whole NYSE, so the scores will differ from CNN's.

## Zones

| Score | Zone |
|---|---|
| Under 25 | Extreme Fear |
| 25 to under 45 | Fear |
| 45 to under 55 | Neutral |
| 55 to under 75 | Greed |
| 75 and over | Extreme Greed |

## Planned API

| Endpoint | Returns |
|---|---|
| `GET /api/v1/current` | Latest score, zone, timestamp, live or End-of-Day, and all components |
| `GET /api/v1/history?from=YYYY-MM-DD&to=YYYY-MM-DD` | Daily readings |
| `GET /api/v1/components` | Component values, scores and sources |
| `GET /api/v1/health` | Last update and status of each data source |

## Roadmap

1. Current reading API, using five of the seven indicators
2. Daily history and re-scoring
3. Unattended live operation on a server
4. All seven indicators and comparison with CNN
5. Web dashboard

Details are in [`.planning/ROADMAP.md`](.planning/ROADMAP.md) and [`.planning/REQUIREMENTS.md`](.planning/REQUIREMENTS.md).

## Data source terms

Yahoo, Cboe and FRED each restrict automated collection, storage or reuse of their data. Check their current terms before running this service, and do not redistribute their data.
