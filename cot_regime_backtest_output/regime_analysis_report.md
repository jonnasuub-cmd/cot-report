# COT Regime Score Backtest Report

Generated: 2026-12-25T23:31:57Z

This report is regenerated from the same current TFF Detailed inputs used by the dashboard. COT observations are Tuesday report dates; signals start at the first available close on or after Friday publication.

## Data Cutoffs

| Market | Latest COT report | Latest signal close | Latest price | Scored rows |
| --- | --- | --- | --- | --- |
| S&P 500 | 2026-12-21 | 2026-12-24 | 2026-12-24 | 449 |
| NASDAQ-100 | 2026-12-21 | 2026-12-24 | 2026-12-24 | 471 |
| Russell 2000 | 2026-12-21 | 2026-12-24 | 2026-12-24 | 153 |
| Dow Jones | 2026-12-21 | 2026-12-24 | 2026-12-24 | 471 |

## Current Tradable COT Signals

| Market | Report date | Signal date | Score | Bucket | Active triggers |
| --- | --- | --- | --- | --- | --- |
| S&P 500 | 2026-12-21 | 2026-12-24 | -2.50 | Caution | asset_mgr 93.8% -2.00 Asset Manager crowding; lev_money 9.8% +0.50 Leveraged Money underexposed; non_reportable 94.4% -1.00 Non-reportable contrarian (retail long) |
| NASDAQ-100 | 2026-12-21 | 2026-12-24 | +0.00 | Mixed | No active extreme trigger |
| Russell 2000 | 2026-12-21 | 2026-12-24 | +0.00 | Mixed | No active extreme trigger |
| Dow Jones | 2026-12-21 | 2026-12-24 | +0.00 | Mixed | No active extreme trigger |

## Forward Returns by Regime Bucket

| Market | Horizon | Bucket | N | Average return | Hit rate | Average drawdown |
| --- | --- | --- | --- | --- | --- | --- |
| S&P 500 | 4w | Mixed | 270 | +1.21% | 67.0% | -2.85% |
| S&P 500 | 4w | Caution | 163 | +0.38% | 67.5% | -2.90% |
| S&P 500 | 4w | Risk-On | 10 | +6.64% | 90.0% | -1.02% |
| S&P 500 | 13w | Mixed | 266 | +4.43% | 76.7% | -4.72% |
| S&P 500 | 13w | Caution | 158 | +1.78% | 66.5% | -6.34% |
| S&P 500 | 13w | Risk-On | 10 | +1.32% | 50.0% | -4.77% |
| S&P 500 | 26w | Mixed | 259 | +8.59% | 78.0% | -6.54% |
| S&P 500 | 26w | Caution | 152 | +4.61% | 69.1% | -9.59% |
| S&P 500 | 26w | Risk-On | 10 | +6.89% | 100.0% | -5.08% |
| NASDAQ-100 | 4w | Mixed | 351 | +1.59% | 64.7% | -3.60% |
| NASDAQ-100 | 4w | Risk-On | 88 | +1.62% | 63.6% | -3.21% |
| NASDAQ-100 | 4w | Caution | 26 | -0.59% | 53.8% | -4.38% |
| NASDAQ-100 | 13w | Mixed | 344 | +4.81% | 70.3% | -6.42% |
| NASDAQ-100 | 13w | Risk-On | 88 | +6.07% | 80.7% | -5.28% |
| NASDAQ-100 | 13w | Caution | 24 | +1.01% | 50.0% | -10.06% |
| NASDAQ-100 | 26w | Mixed | 331 | +9.53% | 73.4% | -8.57% |
| NASDAQ-100 | 26w | Risk-On | 88 | +12.60% | 84.1% | -6.69% |
| NASDAQ-100 | 26w | Caution | 24 | +10.13% | 100.0% | -14.79% |
| Russell 2000 | 4w | Mixed | 147 | +1.09% | 59.2% | -3.25% |
| Russell 2000 | 13w | Mixed | 138 | +3.45% | 68.1% | -5.90% |
| Russell 2000 | 26w | Mixed | 125 | +8.00% | 75.2% | -7.88% |
| Dow Jones | 4w | Mixed | 465 | +0.70% | 63.9% | -2.80% |
| Dow Jones | 13w | Mixed | 456 | +2.34% | 66.4% | -5.13% |
| Dow Jones | 26w | Mixed | 443 | +5.01% | 73.8% | -7.26% |

## Predictivity Diagnostics

| Market | Horizon | N | Score/return r | HAC p | Risk-On minus Caution | Edge HAC p | Drift-adjusted accuracy | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S&P 500 | 4w | 443 | +0.127 | 0.063 | +6.26% | 0.000 | 51.7% | Insufficient |
| S&P 500 | 13w | 434 | +0.157 | 0.162 | -0.46% | 0.834 | 56.7% | Insufficient |
| S&P 500 | 26w | 421 | +0.162 | 0.221 | +2.28% | 0.304 | 54.7% | Insufficient |
| NASDAQ-100 | 4w | 465 | +0.067 | 0.241 | +2.21% | 0.249 | 57.4% | Unclear |
| NASDAQ-100 | 13w | 456 | +0.100 | 0.202 | +5.07% | 0.277 | 51.5% | Unclear |
| NASDAQ-100 | 26w | 443 | +0.114 | 0.110 | +2.46% | 0.608 | 57.6% | Unclear |
| Russell 2000 | 4w | 147 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 13w | 138 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Russell 2000 | 26w | 125 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 4w | 465 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 13w | 456 | n/a | n/a | n/a | n/a | n/a | Insufficient |
| Dow Jones | 26w | 443 | n/a | n/a | n/a | n/a | n/a | Insufficient |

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
