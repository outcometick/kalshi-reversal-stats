# Kalshi 15 分钟涨跌盘：概率到 90–99% 的一方有多大概率翻车？

[English](README.md) · 数据来源：[outcometick](https://outcometick.com/zh?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) · 姊妹仓库：[Polymarket（5 分钟）](https://github.com/outcometick/polymarket-reversal-stats)、[Predict.fun（5 分钟）](https://github.com/outcometick/predict-fun-reversal-stats)

Kalshi 的 15 分钟加密货币涨跌盘里，一方价格首次到 90%、93%、95%、98%、99% 之后，收盘时它仍然输掉的比例有多高？本仓库用逐笔盘口数据统计这个问题，**每天自动更新**。

**覆盖范围：** 2026-12-10 → 2026-12-30（UTC），共 21 天，BTC, BNB, DOGE, ETH, HYPE, SOL, XRP 合计 13,944 个已结算的 15 分钟市场。最近更新 2026-12-30。

## 总览：全币种，中价口径

| 领先方首次到达 | 到达的局数 | 领先方输掉 | 反转率 | 95% 区间 | 触发时平均价 | 胜率 − 价格 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 90% | 13,944 | 1,227 | 8.80% | 8.34% – 9.28% | 0.9016 | 1.04 pp |
| 93% | 13,944 | 884 | 6.34% | 5.95% – 6.76% | 0.9309 | 0.57 pp |
| 95% | 13,944 | 632 | 4.53% | 4.20% – 4.89% | 0.9507 | 0.40 pp |
| 98% | 13,943 | 241 | 1.73% | 1.52% – 1.96% | 0.9803 | 0.24 pp |
| 99% | 13,940 | 114 | 0.82% | 0.68% – 0.98% | 0.9902 | 0.16 pp |

![实际反转率与价格隐含反转率](charts/calibration.svg)

「隐含」= 1 − 触发时的平均价格。实际反转率高于它，说明这个价位的领先方输得比价格暗示的更多；「胜率 − 价格」是站在买方角度看的同一个差值，未计手续费。

## 分币种：各阈值反转率（中价）

| 币种 | 90% | 93% | 95% | 98% | 99% | 95% 触发局数 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **合计** | 8.80% | 6.34% | 4.53% | 1.73% | 0.82% | 13,944 |
| BTC | 9.19% | 6.63% | 4.87% | 2.01% | 0.80% | 1,992 |
| BNB | 8.69% | 6.53% | 4.62% | 1.61% | 0.75% | 1,992 |
| DOGE | 9.74% | 6.88% | 4.97% | 1.71% | 0.75% | 1,992 |
| ETH | 8.69% | 6.02% | 4.42% | 1.66% | 0.90% | 1,992 |
| HYPE | 8.84% | 6.22% | 4.57% | 2.11% | 1.16% | 1,992 |
| SOL | 8.23% | 5.92% | 4.47% | 1.76% | 0.75% | 1,992 |
| XRP | 8.23% | 6.17% | 3.81% | 1.25% | 0.60% | 1,992 |

## 分价格口径：全币种

| 阈值 | 中价 | 买一 | 成交价 |
| --- | ---: | ---: | ---: |
| 90% | 8.80% | 8.79% | 9.81% |
| 93% | 6.34% | 6.27% | 6.53% |
| 95% | 4.53% | 4.42% | 4.79% |
| 98% | 1.73% | 1.69% | 1.96% |
| 99% | 0.82% | 0.80% | 1.03% |

## 随时间变化

![每周反转率](charts/weekly.svg)

## 全部表格

- [`results/summary.csv`](results/summary.csv) — 每个币种 × 阈值：触发数、反转数、反转率、95% Wilson 区间、首次触发平均价、胜率减价格
- [`results/by_price_basis.csv`](results/by_price_basis.csv) — 同上，按价格口径拆开
- [`results/daily.csv`](results/daily.csv) — 按 UTC 日
- [`results/weekly.csv`](results/weekly.csv) — 按周（周一起，UTC）
- [`results/monthly.csv`](results/monthly.csv) — 按月
- [`results/by_hour_utc.csv`](results/by_hour_utc.csv) — 按开盘的 UTC 小时
- [`results/by_seconds_to_close.csv`](results/by_seconds_to_close.csv) — 按首次到达阈值时距收盘的秒数
- [`results/by_loser_peak.csv`](results/by_loser_peak.csv) — 输掉的一方在输之前中价最高到过多少
- [`results/data_quality.csv`](results/data_quality.csv) — 每天每币种：局数、已结算、平局、结果未知、没有双边报价的局数

所有表都由 [`rounds/`](rounds/) 算出：每个 UTC 日一个 gzip CSV，一行一个市场，记录结算结果，以及每种口径、每个阈值下哪一方先到、何时到、价格多少。可以用来核对数字，或换自己的阈值重算。

## 口径

- **局**：一个 15 分钟市场，按开盘时刻归入 UTC 日。
- **触发**：市场窗口内，任一方在所选口径下价格 ≥ 阈值的第一个时刻；这一方即「领先方」。
- **反转**：领先方在结算时输掉。
- 三种价格口径：**中价**、**买一**、**成交价**。Kalshi 的盘口是两个结果各自的买单：Up 即 yes、Down 即 no，yes 以 p 卖出等于 no 以 1 − p 买入，所以 Up 的中价 =（yes 买一 + 1 − no 买一）/ 2，Down 是它的镜像。成交的是同一份合约，所以每笔成交同时给两边定价（Up 用 yes 价，Down 用 no 价）。盘口顶部由 Kalshi 的快照和其后的变动重建。中价只在买卖两边都有报价时计算：没有卖单的盘口直接跳过，不按 1.0 算。所以中价到 99% 要求卖一高于 0.99，只有不足一美分的小档位才会出现，99% 中价那一行局数很少；看 99% 请用买一口径。
- 只统计已结算的局。Kalshi 的市场在指数不低于行权价时结算为 yes，否则为 no，所以没有平局。
- **Wilson 区间**：反转率的 95% 置信区间。
- **胜率 − 价格**：领先方胜率减去首次触发平均价，单位百分点。中价和买一都不是你能买到的价格（买入付卖一），也没扣手续费，这是对市场的描述，不是策略收益。

## 自己复现

代码在 [`reversal_stats/`](reversal_stats/)（Python 3.10+，只用标准库）。

```bash
# 免费样本日，不需要 key
curl -L https://github.com/outcometick/kalshi-data-samples/releases/latest/download/kalshi-data-samples.tar.gz | tar xz
python -m reversal_stats extract --venue kalshi --data ./kalshi-data-samples --day <样本日> --out my-rounds
python -m reversal_stats report --venue kalshi --rounds my-rounds --out my-report

# 订阅覆盖的任意日期范围
pip install outcometick
export OT_KEY="ck_..."
python -m reversal_stats fetch --venue kalshi --from <起始日> --to <结束日> --data ./archive
python -m reversal_stats extract --venue kalshi --data ./archive --from <起始日> --to <结束日> --out my-rounds
```

每天用到的数据：orderbook（当天和前一天的文件：UTC 0 点开盘的市场，快照在前一天的文件里，所以只有一个样本日时这一局没有报价）、trades、markets，来自 [outcometick](https://outcometick.com/zh?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) 归档。样本日见样本仓库 README。

## 数据与许可

市场数据：[outcometick](https://outcometick.com/zh?utm_source=github&utm_medium=readme&utm_campaign=reversal-stats) —— Polymarket、Predict.fun 与 Kalshi 加密涨跌盘逐笔归档（盘口、成交、结算价流），提供免费样本日和托管回测。统计结果与 rounds：CC BY 4.0，署名「outcometick」。代码：MIT。
