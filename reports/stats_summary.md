# Statistical analysis – data to Nov 2026

## 1. Does inflation lead ECB policy?
Correlation of 12-month changes in HICP inflation vs the deposit rate, shifted forward 0–24 months. The link is strongest when the rate is taken **15 months later** (r = 0.87, vs r = -0.23 with no lag): the ECB reacts to inflation with a delay.

![Lead-lag](../docs/images/stats_leadlag.png)

## 2. What drives the Bund 10Y yield?
OLS on 143 monthly observations: `Bund 10Y = 0.29 + 0.66 × DFR + 0.08 × HICP`, **R² = 0.81**. Each 1 pp on the deposit rate goes with about 66 bps on the 10Y Bund; policy rate and inflation together explain 81% of the variation in the yield.

## 3. How stretched are sovereign spreads?
| Spread | Latest | Value (bps) | z-score | Percentile since 2015 |
|---|---|---|---|---|
| BTP-Bund (Italy) | Nov 2026 | 120 | -0.68 | 27% |
| OAT-Bund (France) | Nov 2026 | 152 | +5.01 ⚠️ | 100% |
| Bono-Bund (Spain) | Nov 2026 | 60 | -1.28 | 10% |

![Spread z-scores](../docs/images/stats_spreads.png)

_Method notes: monthly data from the ECB Data Portal; correlations use 12-month changes to remove level trends; z-scores use the full 2015+ history. Correlation is not causation._
