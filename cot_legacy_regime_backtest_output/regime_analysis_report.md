# COT Regime Score Backtest Report

Generated: 2026-12-25T23:32:04Z

This report is regenerated from the same current Legacy COT inputs used by the dashboard. COT observations are Tuesday report dates; signals start at the first available close on or after Friday publication.

## Data Cutoffs

| Market | Latest COT report | Latest signal close | Latest price | Scored rows |
| --- | --- | --- | --- | --- |
| S&P 500 | 2026-12-21 | 2026-12-24 | 2026-12-24 | 449 |
| NASDAQ-100 | 2026-12-21 | 2026-12-24 | 2026-12-24 | 471 |
| VIX Futures | 2026-12-21 | 2026-12-24 | 2026-12-24 | 471 |
| Russell 2000 | 2026-12-21 | 2026-12-24 | 2026-12-24 | 153 |
| Dow Jones | 2026-12-21 | 2026-12-24 | 2026-12-24 | 471 |
| Gold | 2026-12-21 | 2026-12-24 | 2026-12-24 | 471 |

## Current Tradable COT Signals

| Market | Report date | Signal date | Score | Bucket | Active triggers |
| --- | --- | --- | --- | --- | --- |
| S&P 500 | 2026-12-21 | 2026-12-24 | -1.00 | Mixed | nonreportable 94.4% -1.00 Non-reportable contrarian (retail long) |
| NASDAQ-100 | 2026-12-21 | 2026-12-24 | +0.00 | Mixed | No active extreme trigger |
| VIX Futures | 2026-12-21 | 2026-12-24 | +0.00 | Mixed | No active extreme trigger |
| Russell 2000 | 2026-12-21 | 2026-12-24 | +0.00 | Mixed | No active extreme trigger |
| Dow Jones | 2026-12-21 | 2026-12-24 | +0.00 | Mixed | No active extreme trigger |
| Gold | 2026-12-21 | 2026-12-24 | +0.00 | Mixed | No active extreme trigger |

## Forward Returns by Regime Bucket

| Market | Horizon | Bucket | N | Average return | Hit rate | Average drawdown |
| --- | --- | --- | --- | --- | --- | --- |
| S&P 500 | 4w | Mixed | 329 | +0.95% | 67.8% | -2.82% |
| S&P 500 | 4w | Caution | 21 | -0.35% | 61.9% | -3.66% |
| S&P 500 | 4w | Risk-On | 93 | +1.61% | 68.8% | -2.65% |
| S&P 500 | 13w | Mixed | 320 | +3.88% | 75.9% | -5.25% |
| S&P 500 | 13w | Caution | 21 | -3.58% | 23.8% | -9.41% |
| S&P 500 | 13w | Risk-On | 93 | +3.27% | 71.0% | -4.59% |
| S&P 500 | 26w | Mixed | 307 | +7.60% | 75.9% | -7.62% |
| S&P 500 | 26w | Caution | 21 | -3.71% | 28.6% | -15.81% |
| S&P 500 | 26w | Risk-On | 93 | +7.94% | 83.9% | -5.70% |
| NASDAQ-100 | 4w | Mixed | 413 | +1.37% | 63.0% | -3.67% |
| NASDAQ-100 | 4w | Risk-On | 52 | +2.30% | 71.2% | -2.81% |
| NASDAQ-100 | 13w | Mixed | 404 | +4.49% | 68.3% | -6.65% |
| NASDAQ-100 | 13w | Risk-On | 52 | +7.66% | 94.2% | -4.43% |
| NASDAQ-100 | 26w | Mixed | 393 | +10.08% | 76.1% | -8.99% |
| NASDAQ-100 | 26w | Risk-On | 50 | +10.85% | 84.0% | -4.98% |
| VIX Futures | 4w | Mixed | 465 | +6.45% | 50.5% | -13.10% |
| VIX Futures | 13w | Mixed | 456 | +10.70% | 47.4% | -19.42% |
| VIX Futures | 26w | Mixed | 443 | +10.08% | 47.4% | -23.40% |
| Russell 2000 | 4w | Mixed | 147 | +1.09% | 59.2% | -3.25% |
| Russell 2000 | 13w | Mixed | 138 | +3.45% | 68.1% | -5.90% |
| Russell 2000 | 26w | Mixed | 125 | +8.00% | 75.2% | -7.88% |
| Dow Jones | 4w | Mixed | 465 | +0.70% | 63.9% | -2.80% |
| Dow Jones | 13w | Mixed | 456 | +2.34% | 66.4% | -5.13% |
| Dow Jones | 26w | Mixed | 443 | +5.01% | 73.8% | -7.26% |
| Gold | 4w | Mixed | 465 | +1.01% | 56.1% | -2.47% |
| Gold | 13w | Mixed | 456 | +3.57% | 65.4% | -4.05% |
| Gold | 26w | Mixed | 443 | +7.86% | 72.0% | -5.10% |

## Predictivity Diagnostics

| Market | Horizon | N | Score/return r | HAC p | Risk-On minus Caution | Edge HAC p | Drift-adjusted accuracy | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S&P 500 | 4w | 443 | +0.100 | 0.153 | +1.96% | 0.137 | 53.9% | Unclear |
| S&P 500 | 13w | 434 | +0.116 | 0.297 | +6.86% | 0.003 | 57.0% | Supported |
| S&P 500 | 26w | 421 | +0.138 | 0.263 | +11.65% | 0.002 | 56.0% | Supported |
| NASDAQ-100 | 4w | 465 | +0.039 | 0.455 | n/a | n/a | 54.5% | Insufficient |
| NASDAQ-100 | 13w | 456 | +0.070 | 0.266 | n/a | n/a | 54.3% | Insufficient |
| NASDAQ-100 | 26w | 443 | -0.033 | 0.661 | n/a | n/a | 51.7% | Insufficient |
| VIX Futures | 4w | 465 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| VIX Futures | 13w | 456 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| VIX Futures | 26w | 443 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 4w | 147 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 13w | 138 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 26w | 125 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 4w | 465 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 13w | 456 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 26w | 443 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Gold | 4w | 465 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Gold | 13w | 456 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Gold | 26w | 443 | n/a | n/a | n/a | n/a | n/a | Insufficient |

## Interpretation

- Risk-On means the configured COT extremes historically aligned with better forward reward/risk; it is not a guaranteed long signal.
- Caution is primarily an exposure and position-sizing warning, not an automatic short.
- Mixed means the active COT extremes conflict or lack enough conviction for a directional call.
- The backtest is COT-only. Price, volatility, and the unified macro-liquidity score are excluded from the regime score.
- `Supported` requires a positive Risk-On-minus-Caution edge with an overlap-adjusted HAC p-value at or below 0.05 and at least 20 observations in the smaller directional bucket.
- Drift-adjusted accuracy asks whether the score sign predicted a return above or below the prior expanding average, rather than rewarding the model for the equity market's long-run positive drift.

## Caveats

1. The expanding-percentile warmup requires at least 104 prior weekly reports.
2. Equity-index drift can keep average returns positive even in Caution buckets.
3. Long-horizon observations overlap. The main evidence table therefore uses Newey-West HAC statistics with lags tied to the forecast horizon; conventional permutation and Welch statistics remain in the CSV only as secondary diagnostics.
4. Publication timing is approximated using the first available market close on or after Friday release.
5. Latest rows may lack longer-horizon returns until enough future price history exists.
6. Percentile ranks are walk-forward, but the rule thresholds and weights are fixed researcher choices rather than rules selected in a sealed out-of-sample training process.
