# Kalshi 15-minute Up/Down: how often does a 90–99% favourite lose?

[中文](README.zh-CN.md) · Data: [outcometick](https://outcometick.com?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) · Sister repos: [Polymarket (5m)](https://github.com/outcometick/polymarket-reversal-stats), [Predict.fun (5m)](https://github.com/outcometick/predict-fun-reversal-stats)

In Kalshi's 15-minute crypto Up/Down markets, once one side's price first reaches 90%, 93%, 95%, 98% or 99%, how often does that side still lose at the close? This repository answers that from tick-level order-book data and **updates itself every day**.

**Coverage:** 2026-12-10 → 2026-12-10 (UTC), 1 days, 616 settled 15-minute markets across BTC, BNB, DOGE, ETH, HYPE, SOL, XRP. Last updated 2026-12-10.

## Headline — all assets, mid price

| favourite first reached | rounds that got there | favourite lost | reversal rate | 95% interval | avg price at trigger | win rate − price |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 90% | 616 | 79 | 12.82% | 10.41% – 15.70% | 0.9019 | -3.01 pp |
| 93% | 616 | 54 | 8.77% | 6.78% – 11.26% | 0.9312 | -1.89 pp |
| 95% | 616 | 41 | 6.66% | 4.94% – 8.90% | 0.9509 | -1.75 pp |
| 98% | 616 | 20 | 3.25% | 2.11% – 4.96% | 0.9802 | -1.27 pp |
| 99% | 616 | 9 | 1.46% | 0.77% – 2.75% | 0.9902 | -0.48 pp |

![realised vs implied reversal rate](charts/calibration.svg)

*Implied* is 1 − the average price paid at the trigger. When the realised rate sits above it, the favourite at that price lost more often than its price said; "win rate − price" is the same gap seen from the buyer's side, before fees.

## By asset — reversal rate at each threshold (mid)

| asset | 90% | 93% | 95% | 98% | 99% | rounds at 95% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **all** | 12.82% | 8.77% | 6.66% | 3.25% | 1.46% | 616 |
| BTC | 9.09% | 4.54% | 3.41% | 2.27% | 1.14% | 88 |
| BNB | 10.23% | 7.96% | 6.82% | 4.54% | 3.41% | 88 |
| DOGE | 11.36% | 5.68% | 4.54% | 2.27% | 1.14% | 88 |
| ETH | 14.77% | 7.96% | 6.82% | 2.27% | 0.00% | 88 |
| HYPE | 10.23% | 7.96% | 7.96% | 2.27% | 2.27% | 88 |
| SOL | 17.05% | 14.77% | 9.09% | 6.82% | 2.27% | 88 |
| XRP | 17.05% | 12.50% | 7.96% | 2.27% | 0.00% | 88 |

## By price basis — all assets

| threshold | mid | best bid | trade |
| --- | ---: | ---: | ---: |
| 90% | 12.82% | 12.82% | 13.96% |
| 93% | 8.77% | 8.77% | 9.25% |
| 95% | 6.66% | 6.01% | 6.82% |
| 98% | 3.25% | 3.08% | 3.57% |
| 99% | 1.46% | 1.46% | 2.11% |

## Over time

![weekly reversal rate](charts/weekly.svg)

## All the tables

- [`results/summary.csv`](results/summary.csv) — per asset × threshold: triggers, reversals, rate, 95% Wilson interval, average trigger price, win rate minus price
- [`results/by_price_basis.csv`](results/by_price_basis.csv) — the same, for each price basis
- [`results/daily.csv`](results/daily.csv) — per UTC day
- [`results/weekly.csv`](results/weekly.csv) — per week (Monday start, UTC)
- [`results/monthly.csv`](results/monthly.csv) — per month
- [`results/by_hour_utc.csv`](results/by_hour_utc.csv) — by the hour the market opened (UTC)
- [`results/by_seconds_to_close.csv`](results/by_seconds_to_close.csv) — by how many seconds before the close the threshold was first reached
- [`results/by_loser_peak.csv`](results/by_loser_peak.csv) — how high the losing side's mid price got before it lost
- [`results/data_quality.csv`](results/data_quality.csv) — per day and asset: rounds, settled, flat, unknown, rounds with no two-sided quote

Every table is computed from [`rounds/`](rounds/): one gzip CSV per UTC day, one row per market, with the outcome and — for each basis and threshold — which side got there first, when, and at what price. Use it to re-check a number or try your own thresholds.

## Definitions

- **Round**: one 15-minute market, assigned to the UTC day it opens.
- **Trigger**: the first moment inside the market's window when either side's price on the chosen basis is ≥ the threshold. That side is the favourite.
- **Reversal**: the favourite lost at settlement.
- Three price bases: **mid**, **best bid**, and **trade** = the price of a print. A Kalshi book is bids on both outcomes: Up is yes and Down is no, and a yes ask at p is a no bid at 1 − p, so mid = (yes bid + 1 − no bid) / 2 for Up and its mirror for Down. One contract trades, so every print prices both sides (yes price for Up, no price for Down). The top of book is rebuilt from Kalshi's snapshot and the changes after it. Mid is counted only while both sides are quoted: a book with no ask is skipped rather than priced as 1.0. So a 99% mid needs an ask above 0.99, which only sub-cent ticks allow, and the 99% mid row has few rounds; for the 99% line read the best-bid basis.
- Only settled rounds count. A Kalshi market settles yes when the index is at or above its strike and no otherwise, so there is no flat close.
- **Wilson interval**: 95% score interval on the reversal rate.
- **Win rate − price**: favourite win rate minus the average trigger price, in percentage points. Mid and best bid are not prices you can buy at (you pay the ask), and no fees are included — read it as a description of the market, not as a strategy result.

## Reproduce it

Code is in [`reversal_stats/`](reversal_stats/) (Python 3.10+, standard library only).

```bash
# one free sample day, no key
curl -L https://github.com/outcometick/kalshi-data-samples/releases/latest/download/kalshi-data-samples.tar.gz | tar xz
python -m reversal_stats extract --venue kalshi --data ./kalshi-data-samples --day <sample day> --out my-rounds
python -m reversal_stats report --venue kalshi --rounds my-rounds --out my-report

# any range you have a data subscription for
pip install outcometick
export OT_KEY="ck_..."
python -m reversal_stats fetch --venue kalshi --from <first day> --to <last day> --data ./archive
python -m reversal_stats extract --venue kalshi --data ./archive --from <first day> --to <last day> --out my-rounds
```

Inputs per day: orderbook (that day's file and the one before it: a market that opens at 00:00 UTC has its snapshot in the previous day's file, so with a single sample day that one market gets no quotes), trades and markets, as delivered by the [outcometick](https://outcometick.com?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) archive. The sample README names its day.

## Data and license

Market data: [outcometick](https://outcometick.com?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) — tick-level Polymarket, Predict.fun and Kalshi crypto Up/Down archives (order books, trades, settlement feeds), free sample days, and a hosted backtester. Results and rounds: CC BY 4.0, attribution "outcometick". Code: MIT.
