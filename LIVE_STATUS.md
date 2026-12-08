# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-08  GOLD 2026-12-07           1.3588        1.9066         1.8110       1.7310       1.8176            28.85        -3.202        -5.633             0          0.717
2026-12-08   BTC 2026-12-07           9.3660        5.0203         5.2764       4.1617       4.8430            92.53        -9.132       -15.467             0          0.283
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=42)
- mean QLIKE (lower is better): persist 10.651, ewma 1.772, garch 1.281, har 1.607, ens 1.508
- Ensemble better than ewma: one-sided p=0.111 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.161 (non-overlapping n=9)
- VaR95 violations 8/42 (19.0% vs 5%), binomial p=0.001
- status: monitoring only (need 120 matured forecasts, have 42)
### GOLD (N=31)
- mean QLIKE (lower is better): persist 0.595, ewma 0.490, garch 0.530, har 0.501, ens 0.501
- Ensemble better than ewma: one-sided p=0.813 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.809 (non-overlapping n=7)
- VaR95 violations 5/31 (16.1% vs 5%), binomial p=0.018
- status: monitoring only (need 120 matured forecasts, have 31)