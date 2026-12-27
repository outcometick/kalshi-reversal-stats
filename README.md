# Kalshi 15-minute Up/Down: how often does a 90–99% favourite lose?

[中文](README.zh-CN.md) · Data: [outcometick](https://outcometick.com?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) · Sister repos: [Polymarket (5m)](https://github.com/outcometick/polymarket-reversal-stats), [Predict.fun (5m)](https://github.com/outcometick/predict-fun-reversal-stats)

In Kalshi's 15-minute crypto Up/Down markets, once one side's price first reaches 90%, 93%, 95%, 98% or 99%, how often does that side still lose at the close? This repository answers that from tick-level order-book data and **updates itself every day**.

**Coverage:** 2026-12-10 → 2026-12-15 (UTC), 6 days, 3,976 settled 15-minute markets across BTC, BNB, DOGE, ETH, HYPE, SOL, XRP. Last updated 2026-12-15.

## Headline — all assets, mid price

| favourite first reached | rounds that got there | favourite lost | reversal rate | 95% interval | avg price at trigger | win rate − price |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 90% | 3,976 | 381 | 9.58% | 8.71% – 10.54% | 0.9017 | 0.24 pp |
| 93% | 3,976 | 279 | 7.02% | 6.26% – 7.85% | 0.9309 | -0.11 pp |
| 95% | 3,976 | 202 | 5.08% | 4.44% – 5.81% | 0.9507 | -0.15 pp |
| 98% | 3,976 | 80 | 2.01% | 1.62% – 2.50% | 0.9802 | -0.03 pp |
| 99% | 3,976 | 36 | 0.91% | 0.66% – 1.25% | 0.9902 | 0.08 pp |

![realised vs implied reversal rate](charts/calibration.svg)

*Implied* is 1 − the average price paid at the trigger. When the realised rate sits above it, the favourite at that price lost more often than its price said; "win rate − price" is the same gap seen from the buyer's side, before fees.

## By asset — reversal rate at each threshold (mid)

| asset | 90% | 93% | 95% | 98% | 99% | rounds at 95% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **all** | 9.58% | 7.02% | 5.08% | 2.01% | 0.91% | 3,976 |
| BTC | 8.28% | 6.16% | 4.93% | 2.11% | 1.06% | 568 |
| BNB | 8.98% | 6.69% | 5.28% | 2.11% | 1.06% | 568 |
| DOGE | 11.97% | 8.28% | 6.16% | 2.46% | 1.06% | 568 |
| ETH | 9.15% | 6.16% | 4.22% | 1.23% | 0.53% | 568 |
| HYPE | 7.92% | 5.81% | 4.58% | 2.11% | 1.06% | 568 |
| SOL | 10.91% | 8.63% | 6.34% | 3.17% | 1.41% | 568 |
| XRP | 9.86% | 7.39% | 4.05% | 0.88% | 0.18% | 568 |

## By price basis — all assets

| threshold | mid | best bid | trade |
| --- | ---: | ---: | ---: |
| 90% | 9.58% | 9.56% | 10.41% |
| 93% | 7.02% | 7.02% | 7.24% |
| 95% | 5.08% | 4.78% | 5.43% |
| 98% | 2.01% | 1.96% | 2.16% |
| 99% | 0.91% | 0.91% | 1.13% |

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
