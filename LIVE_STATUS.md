# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-31   BTC 2026-12-29           1.1922        3.5876         3.8459       3.1270       3.5327            67.49        -6.528       -11.342             0          0.306
2026-12-31  GOLD 2026-12-30           0.9016        1.5569         1.4932       1.4984       1.5164            24.07        -2.615        -4.600             0          0.694
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=63)
- mean QLIKE (lower is better): persist 7.284, ewma 1.302, garch 0.988, har 1.171, ens 1.121
- Ensemble better than ewma: one-sided p=0.104 (non-overlapping n=13)
- Ensemble better than persist: one-sided p=0.155 (non-overlapping n=13)
- VaR95 violations 8/63 (12.7% vs 5%), binomial p=0.013
- status: monitoring only (need 120 matured forecasts, have 63)
### GOLD (N=46)
- mean QLIKE (lower is better): persist 0.796, ewma 0.470, garch 0.484, har 0.460, ens 0.467
- Ensemble better than ewma: one-sided p=0.723 (non-overlapping n=10)
- Ensemble better than persist: one-sided p=0.454 (non-overlapping n=10)
- VaR95 violations 5/46 (10.9% vs 5%), binomial p=0.079
- status: monitoring only (need 120 matured forecasts, have 46)