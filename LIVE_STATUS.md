# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-09  GOLD 2026-12-08           1.2842        1.8502         1.7592       1.6877        1.767            28.05        -3.107        -5.467             0          0.716
2026-12-09   BTC 2026-12-08           7.9838        4.8677         5.0740       4.1505        4.714            90.06        -8.854       -14.997             0          0.284
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=42)
- mean QLIKE (lower is better): persist 10.651, ewma 1.772, garch 1.281, har 1.607, ens 1.508
- Ensemble better than ewma: one-sided p=0.111 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.161 (non-overlapping n=9)
- VaR95 violations 8/42 (19.0% vs 5%), binomial p=0.001
- status: monitoring only (need 120 matured forecasts, have 42)
### GOLD (N=32)
- mean QLIKE (lower is better): persist 0.583, ewma 0.485, garch 0.521, har 0.491, ens 0.493
- Ensemble better than ewma: one-sided p=0.813 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.809 (non-overlapping n=7)
- VaR95 violations 5/32 (15.6% vs 5%), binomial p=0.020
- status: monitoring only (need 120 matured forecasts, have 32)