# COT Regime Score Backtest Report

Generated: 2026-12-05T02:01:44Z

This report is regenerated from the same current TFF Detailed inputs used by the dashboard. COT observations are Tuesday report dates; signals start at the first available close on or after Friday publication.

## Data Cutoffs

| Market | Latest COT report | Latest signal close | Latest price | Scored rows |
| --- | --- | --- | --- | --- |
| S&P 500 | 2026-12-01 | 2026-12-04 | 2026-12-04 | 445 |
| NASDAQ-100 | 2026-12-01 | 2026-12-04 | 2026-12-04 | 467 |
| Russell 2000 | 2026-12-01 | 2026-12-04 | 2026-12-04 | 149 |
| Dow Jones | 2026-12-01 | 2026-12-04 | 2026-12-04 | 467 |

## Current Tradable COT Signals

| Market | Report date | Signal date | Score | Bucket | Active triggers |
| --- | --- | --- | --- | --- | --- |
| S&P 500 | 2026-12-01 | 2026-12-04 | +0.00 | Mixed | No active extreme trigger |
| NASDAQ-100 | 2026-12-01 | 2026-12-04 | -0.75 | Mixed | non_reportable 93.9% -0.75 Non-reportable contrarian (retail long) |
| Russell 2000 | 2026-12-01 | 2026-12-04 | +0.00 | Mixed | No active extreme trigger |
| Dow Jones | 2026-12-01 | 2026-12-04 | +0.00 | Mixed | No active extreme trigger |

## Forward Returns by Regime Bucket

| Market | Horizon | Bucket | N | Average return | Hit rate | Average drawdown |
| --- | --- | --- | --- | --- | --- | --- |
| S&P 500 | 4w | Mixed | 267 | +1.24% | 67.4% | -2.83% |
| S&P 500 | 4w | Caution | 163 | +0.38% | 67.5% | -2.90% |
| S&P 500 | 4w | Risk-On | 10 | +6.64% | 90.0% | -1.02% |
| S&P 500 | 13w | Mixed | 263 | +4.55% | 77.6% | -4.66% |
| S&P 500 | 13w | Caution | 158 | +1.78% | 66.5% | -6.34% |
| S&P 500 | 13w | Risk-On | 10 | +1.32% | 50.0% | -4.77% |
| S&P 500 | 26w | Mixed | 256 | +8.72% | 78.9% | -6.53% |
| S&P 500 | 26w | Caution | 152 | +4.61% | 69.1% | -9.59% |
| S&P 500 | 26w | Risk-On | 10 | +6.89% | 100.0% | -5.08% |
| NASDAQ-100 | 4w | Mixed | 349 | +1.59% | 64.8% | -3.59% |
| NASDAQ-100 | 4w | Risk-On | 88 | +1.62% | 63.6% | -3.21% |
| NASDAQ-100 | 4w | Caution | 25 | -0.53% | 56.0% | -4.26% |
| NASDAQ-100 | 13w | Mixed | 341 | +4.93% | 71.0% | -6.35% |
| NASDAQ-100 | 13w | Risk-On | 88 | +6.07% | 80.7% | -5.28% |
| NASDAQ-100 | 13w | Caution | 24 | +1.01% | 50.0% | -10.06% |
| NASDAQ-100 | 26w | Mixed | 328 | +9.69% | 74.1% | -8.51% |
| NASDAQ-100 | 26w | Risk-On | 88 | +12.60% | 84.1% | -6.69% |
| NASDAQ-100 | 26w | Caution | 24 | +10.13% | 100.0% | -14.79% |
| Russell 2000 | 4w | Mixed | 144 | +1.14% | 59.7% | -3.23% |
| Russell 2000 | 13w | Mixed | 135 | +3.70% | 69.6% | -5.78% |
| Russell 2000 | 26w | Mixed | 122 | +8.41% | 77.0% | -7.79% |
| Dow Jones | 4w | Mixed | 462 | +0.71% | 64.1% | -2.78% |
| Dow Jones | 13w | Mixed | 453 | +2.39% | 66.9% | -5.11% |
| Dow Jones | 26w | Mixed | 440 | +5.07% | 74.3% | -7.26% |

## Predictivity Diagnostics

| Market | Horizon | N | Score/return r | HAC p | Risk-On minus Caution | Edge HAC p | Drift-adjusted accuracy | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S&P 500 | 4w | 440 | +0.127 | 0.063 | +6.26% | 0.000 | 51.6% | Insufficient |
| S&P 500 | 13w | 431 | +0.158 | 0.162 | -0.46% | 0.834 | 56.5% | Insufficient |
| S&P 500 | 26w | 418 | +0.169 | 0.206 | +2.28% | 0.304 | 55.2% | Insufficient |
| NASDAQ-100 | 4w | 462 | +0.066 | 0.253 | +2.15% | 0.273 | 57.3% | Unclear |
| NASDAQ-100 | 13w | 453 | +0.094 | 0.235 | +5.07% | 0.277 | 51.2% | Unclear |
| NASDAQ-100 | 26w | 440 | +0.114 | 0.112 | +2.46% | 0.608 | 57.7% | Unclear |
| Russell 2000 | 4w | 144 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 13w | 135 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 26w | 122 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 4w | 462 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 13w | 453 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 26w | 440 | n/a | n/a | n/a | n/a | n/a | Insufficient |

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
