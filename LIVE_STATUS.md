# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-24   BTC 2026-12-22           3.6291        4.1914         4.3997       4.1489       4.2481            81.16        -7.793       -13.200             0           0.29
2026-12-24  GOLD 2026-12-23           1.4923        1.6810         1.6051       1.6630       1.6500            26.19        -2.824        -4.968             0           0.71
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=56)
- mean QLIKE (lower is better): persist 8.092, ewma 1.418, garch 1.060, har 1.270, ens 1.213
- Ensemble better than ewma: one-sided p=0.103 (non-overlapping n=12)
- Ensemble better than persist: one-sided p=0.155 (non-overlapping n=12)
- VaR95 violations 8/56 (14.3% vs 5%), binomial p=0.006
- status: monitoring only (need 120 matured forecasts, have 56)
### GOLD (N=42)
- mean QLIKE (lower is better): persist 0.803, ewma 0.458, garch 0.480, har 0.449, ens 0.458
- Ensemble better than ewma: one-sided p=0.743 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.507 (non-overlapping n=9)
- VaR95 violations 5/42 (11.9% vs 5%), binomial p=0.057
- status: monitoring only (need 120 matured forecasts, have 42)