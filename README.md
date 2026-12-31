# Kalshi 15-minute Up/Down: how often does a 90–99% favourite lose?

[中文](README.zh-CN.md) · Data: [outcometick](https://outcometick.com?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) · Sister repos: [Polymarket (5m)](https://github.com/outcometick/polymarket-reversal-stats), [Predict.fun (5m)](https://github.com/outcometick/predict-fun-reversal-stats)

In Kalshi's 15-minute crypto Up/Down markets, once one side's price first reaches 90%, 93%, 95%, 98% or 99%, how often does that side still lose at the close? This repository answers that from tick-level order-book data and **updates itself every day**.

**Coverage:** 2026-12-10 → 2026-12-29 (UTC), 20 days, 13,272 settled 15-minute markets across BTC, BNB, DOGE, ETH, HYPE, SOL, XRP. Last updated 2026-12-29.

## Headline — all assets, mid price

| favourite first reached | rounds that got there | favourite lost | reversal rate | 95% interval | avg price at trigger | win rate − price |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 90% | 13,272 | 1,179 | 8.88% | 8.41% – 9.38% | 0.9016 | 0.95 pp |
| 93% | 13,272 | 851 | 6.41% | 6.01% – 6.84% | 0.9309 | 0.50 pp |
| 95% | 13,272 | 606 | 4.57% | 4.22% – 4.93% | 0.9507 | 0.36 pp |
| 98% | 13,271 | 227 | 1.71% | 1.50% – 1.95% | 0.9803 | 0.26 pp |
| 99% | 13,268 | 107 | 0.81% | 0.67% – 0.97% | 0.9902 | 0.17 pp |

![realised vs implied reversal rate](charts/calibration.svg)

*Implied* is 1 − the average price paid at the trigger. When the realised rate sits above it, the favourite at that price lost more often than its price said; "win rate − price" is the same gap seen from the buyer's side, before fees.

## By asset — reversal rate at each threshold (mid)

| asset | 90% | 93% | 95% | 98% | 99% | rounds at 95% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **all** | 8.88% | 6.41% | 4.57% | 1.71% | 0.81% | 13,272 |
| BTC | 9.39% | 6.80% | 5.01% | 2.00% | 0.84% | 1,896 |
| BNB | 8.65% | 6.54% | 4.59% | 1.58% | 0.69% | 1,896 |
| DOGE | 9.76% | 6.91% | 4.96% | 1.64% | 0.69% | 1,896 |
| ETH | 8.76% | 5.91% | 4.43% | 1.64% | 0.90% | 1,896 |
| HYPE | 8.97% | 6.28% | 4.54% | 2.11% | 1.21% | 1,896 |
| SOL | 8.28% | 6.12% | 4.54% | 1.74% | 0.74% | 1,896 |
| XRP | 8.39% | 6.33% | 3.90% | 1.27% | 0.58% | 1,896 |

## By price basis — all assets

| threshold | mid | best bid | trade |
| --- | ---: | ---: | ---: |
| 90% | 8.88% | 8.88% | 9.91% |
| 93% | 6.41% | 6.34% | 6.61% |
| 95% | 4.57% | 4.45% | 4.84% |
| 98% | 1.71% | 1.67% | 1.95% |
| 99% | 0.81% | 0.79% | 1.02% |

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
