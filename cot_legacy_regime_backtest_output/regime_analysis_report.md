# COT Regime Score Backtest Report

Generated: 2026-12-05T02:01:54Z

This report is regenerated from the same current Legacy COT inputs used by the dashboard. COT observations are Tuesday report dates; signals start at the first available close on or after Friday publication.

## Data Cutoffs

| Market | Latest COT report | Latest signal close | Latest price | Scored rows |
| --- | --- | --- | --- | --- |
| S&P 500 | 2026-12-01 | 2026-12-04 | 2026-12-04 | 445 |
| NASDAQ-100 | 2026-12-01 | 2026-12-04 | 2026-12-04 | 467 |
| VIX Futures | 2026-12-01 | 2026-12-04 | 2026-12-04 | 467 |
| Russell 2000 | 2026-12-01 | 2026-12-04 | 2026-12-04 | 149 |
| Dow Jones | 2026-12-01 | 2026-12-04 | 2026-12-04 | 467 |
| Gold | 2026-12-01 | 2026-12-04 | 2026-12-04 | 467 |

## Current Tradable COT Signals

| Market | Report date | Signal date | Score | Bucket | Active triggers |
| --- | --- | --- | --- | --- | --- |
| S&P 500 | 2026-12-01 | 2026-12-04 | +0.00 | Mixed | No active extreme trigger |
| NASDAQ-100 | 2026-12-01 | 2026-12-04 | -1.00 | Mixed | nonreportable 93.9% -1.00 Non-reportable contrarian (retail long) |
| VIX Futures | 2026-12-01 | 2026-12-04 | +0.00 | Mixed | No active extreme trigger |
| Russell 2000 | 2026-12-01 | 2026-12-04 | +0.00 | Mixed | No active extreme trigger |
| Dow Jones | 2026-12-01 | 2026-12-04 | +0.00 | Mixed | No active extreme trigger |
| Gold | 2026-12-01 | 2026-12-04 | +0.00 | Mixed | No active extreme trigger |

## Forward Returns by Regime Bucket

| Market | Horizon | Bucket | N | Average return | Hit rate | Average drawdown |
| --- | --- | --- | --- | --- | --- | --- |
| S&P 500 | 4w | Mixed | 326 | +0.97% | 68.1% | -2.80% |
| S&P 500 | 4w | Caution | 21 | -0.35% | 61.9% | -3.66% |
| S&P 500 | 4w | Risk-On | 93 | +1.61% | 68.8% | -2.65% |
| S&P 500 | 13w | Mixed | 317 | +3.98% | 76.7% | -5.21% |
| S&P 500 | 13w | Caution | 21 | -3.58% | 23.8% | -9.41% |
| S&P 500 | 13w | Risk-On | 93 | +3.27% | 71.0% | -4.59% |
| S&P 500 | 26w | Mixed | 305 | +7.66% | 76.4% | -7.62% |
| S&P 500 | 26w | Caution | 21 | -3.71% | 28.6% | -15.81% |
| S&P 500 | 26w | Risk-On | 92 | +8.07% | 84.8% | -5.69% |
| NASDAQ-100 | 4w | Mixed | 410 | +1.38% | 63.2% | -3.65% |
| NASDAQ-100 | 4w | Risk-On | 52 | +2.30% | 71.2% | -2.81% |
| NASDAQ-100 | 13w | Mixed | 401 | +4.59% | 68.8% | -6.58% |
| NASDAQ-100 | 13w | Risk-On | 52 | +7.66% | 94.2% | -4.43% |
| NASDAQ-100 | 26w | Mixed | 392 | +10.13% | 76.3% | -8.97% |
| NASDAQ-100 | 26w | Risk-On | 48 | +11.68% | 87.5% | -4.54% |
| VIX Futures | 4w | Mixed | 463 | +6.55% | 50.5% | -13.03% |
| VIX Futures | 13w | Mixed | 454 | +10.60% | 47.1% | -19.47% |
| VIX Futures | 26w | Mixed | 440 | +10.04% | 47.0% | -23.40% |
| Russell 2000 | 4w | Mixed | 144 | +1.14% | 59.7% | -3.23% |
| Russell 2000 | 13w | Mixed | 135 | +3.70% | 69.6% | -5.78% |
| Russell 2000 | 26w | Mixed | 122 | +8.41% | 77.0% | -7.79% |
| Dow Jones | 4w | Mixed | 462 | +0.71% | 64.1% | -2.78% |
| Dow Jones | 13w | Mixed | 453 | +2.39% | 66.9% | -5.11% |
| Dow Jones | 26w | Mixed | 440 | +5.07% | 74.3% | -7.26% |
| Gold | 4w | Mixed | 462 | +1.03% | 56.3% | -2.43% |
| Gold | 13w | Mixed | 453 | +3.70% | 65.8% | -3.94% |
| Gold | 26w | Mixed | 440 | +8.00% | 72.5% | -5.02% |

## Predictivity Diagnostics

| Market | Horizon | N | Score/return r | HAC p | Risk-On minus Caution | Edge HAC p | Drift-adjusted accuracy | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S&P 500 | 4w | 440 | +0.098 | 0.163 | +1.96% | 0.137 | 53.7% | Unclear |
| S&P 500 | 13w | 431 | +0.111 | 0.322 | +6.86% | 0.003 | 56.6% | Supported |
| S&P 500 | 26w | 418 | +0.140 | 0.259 | +11.78% | 0.002 | 56.0% | Supported |
| NASDAQ-100 | 4w | 462 | +0.039 | 0.462 | n/a | n/a | 54.3% | Insufficient |
| NASDAQ-100 | 13w | 453 | +0.065 | 0.305 | n/a | n/a | 54.1% | Insufficient |
| NASDAQ-100 | 26w | 440 | -0.020 | 0.777 | n/a | n/a | 52.3% | Insufficient |
| VIX Futures | 4w | 463 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| VIX Futures | 13w | 454 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| VIX Futures | 26w | 440 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 4w | 144 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 13w | 135 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 26w | 122 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 4w | 462 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 13w | 453 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 26w | 440 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Gold | 4w | 462 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Gold | 13w | 453 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Gold | 26w | 440 | n/a | n/a | n/a | n/a | n/a | Insufficient |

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
