# 2021 European Energy Crisis — Data

## Files

**`master_2021.csv`** — 255 trading days, Jan–Dec 2021, 13 columns.

| Column | Unit | Source |
|---|---|---|
| `date` | YYYY-MM-DD | — |
| `ttf_eur_mwh` | €/MWh | Yahoo Finance `TTF=F` |
| `eua_eur_tonne` | €/tonne | ICE EUA via Investing.com |
| `power_eur_mwh` | €/MWh | SMARD.de (Bundesnetzagentur) |
| `ttf_cal22` | €/MWh | TTF Yearly Futures via Investing.com |
| `pwr_cal22` | €/MWh | German Base Yearly Futures via Investing.com |
| `ttf_idx` / `eua_idx` / `power_idx` | 100 = Jan 4 | Spot series indexed |
| `ttf_cal22_idx` / `pwr_cal22_idx` | 100 = Jan 4 | Forward series indexed |
| `css` | €/MWh | `power − (ttf/0.50) − (eua×0.40)` |
| `fwd_css` | €/MWh | `pwr_cal22 − (ttf_cal22/0.50) − (eua×0.40)` |

**`storage_2017_2021.csv`** — 1,826 daily rows, 2 columns: `date`, `storage_pct`. Source: GIE AGSI+.

---

## Key levels

| Series | Jan 2021 | Oct 2021 |
|---|---|---|
| TTF spot | €20/MWh | €116/MWh |
| TTF Cal-22 | €16/MWh | €55/MWh |
| Power Cal-22 | €48/MWh | €130/MWh |
| EUA | €34/t | €60/t |
| Storage (Sep) | — | 71% vs 94% prior year |

Trade entry April 28 (`fwd_css` < 0): long Cal-22 power €57, short Cal-22 TTF €19. Exit Oct 28: **+€32/MWh**.
