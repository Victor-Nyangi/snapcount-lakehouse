# What snapcount-lakehouse costs

The target is under $1 a month with the stack up, and $0 with it down (only the state bucket,
a few KB, survives `make down`). The AWS Budget `snapcount-lake-monthly` emails at 80% of $5
actual and 100% of $5 forecast.

## How to measure

```bash
make cost      # last 30 days: Project-tagged spend, then the whole account by service
make scanned   # Athena bytes scanned by the last dbt invocation
```

The tag-filtered number needs `Project` activated as a cost allocation tag and lags by up to a
day. In a dedicated account the by-service table is the one to trust.

## Expected, before any real run

| Service | Driver | Unit price (eu-west-1) | Expected per month |
|---|---|---|---|
| S3 storage | ~1.4 MB per ingest (games.parquet 0.52 MB, stats_player_week_2025 0.86 MB) plus Iceberg files | ~$0.023 per GB-month | < $0.01 |
| S3 requests | ingest PUT/LIST, Athena GET/LIST | ~$0.005 per 1,000 PUT/LIST | < $0.01 |
| Athena | 10 MB minimum billed per query; a `dbt build` is ~50-80 queries | $5 per TB scanned | < $0.01 per build |
| Lambda | a few 256 MB invocations of a few seconds | free tier | $0.00 |
| Glue Data Catalog | ~10 tables, few requests | free tier (1M objects, 1M requests) | $0.00 |
| CloudWatch Logs | one log line per invocation, 14-day retention | ~$0.57 per GB ingested | < $0.01 |
| AWS Budgets | one budget | first two free | $0.00 |

## Measured

| Date | Event | Athena scanned | Cost so far (tagged) | Cost so far (account) | Notes |
|---|---|---|---|---|---|
| 2026-11-21 | first `make up` + `ingest` + `build` | 0.6 MB | n/a (tag not active until 2026-11-30) | — | PASS=61 WARN=0 ERROR=0 in 2 min 6 s |
| 2026-11-21 | `make down`, then full rebuild | 0.6 MB | n/a | — | teardown clean; rebuild identical row counts (18,522 / 3,033 / 2,019 / 352), parity tests pass, PASS=61 in 2 min 4 s |
| 2026-12-09 | +18 days (`make cost`, 30-day window) | — | $0.0000112 | about $0.0134 | target was < $0.25 by day 7; well under. See the subsection below. |

### 2026-12-09: first 30 days

`make cost` run on 2026-12-09, window 2026-11-09 to 2026-12-10 (30 days, UnblendedCost, USD).
The window includes the 2026-11-21 teardown and rebuild (`make down`, `make up`, ingest, build:
PASS=61, 0.6 MB scanned). The tag was activated on 2026-11-30, so the project-tagged figure only
covers spend after that date.

| Service | Cost, whole account (30 days) |
|---|---|
| S3 | $0.0106 (Nov $0.0106, Dec $0.0000112) |
| Athena | $0.0028 |
| Glue, Lambda, CloudWatch, Tax | $0 |
| **Total** | **about $0.0134** |

Project-tagged (`Project=snapcount-lakehouse`): $0.00 for November, $0.0000112 for December.

Verdict: about 1.3 cents over 30 days, against the < $1/month target. Milestone 1's cost
criterion is met.

Caveat: each `make cost` run makes two Cost Explorer API calls at $0.01 each, which is more than
the stack itself costs in a month. Run it sparingly; the AWS Budget is the ongoing guard.
