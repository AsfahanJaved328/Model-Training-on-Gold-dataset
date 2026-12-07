# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-05  GOLD 2026-12-04           1.3960        1.9665         1.8601       1.7650       1.8657            29.62        -3.303        -5.810             0          0.703
2026-12-07   BTC 2026-12-06           9.3353        5.1503         5.4569       4.1184       4.9418            94.41        -9.362       -15.858             0          0.285
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=41)
- mean QLIKE (lower is better): persist 8.454, ewma 1.421, garch 1.052, har 1.306, ens 1.222
- Ensemble better than ewma: one-sided p=0.111 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.161 (non-overlapping n=9)
- VaR95 violations 7/41 (17.1% vs 5%), binomial p=0.004
- status: monitoring only (need 120 matured forecasts, have 41)
### GOLD (N=30)
- mean QLIKE (lower is better): persist 0.599, ewma 0.497, garch 0.541, har 0.513, ens 0.511
- Ensemble better than ewma: one-sided p=0.906 (non-overlapping n=6)
- Ensemble better than persist: one-sided p=0.936 (non-overlapping n=6)
- VaR95 violations 5/30 (16.7% vs 5%), binomial p=0.016
- status: monitoring only (need 120 matured forecasts, have 30)