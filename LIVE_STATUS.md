# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-05  GOLD 2026-12-04           1.3960        1.9665         1.8601       1.7650       1.8657            29.62        -3.303         -5.81             0          0.703
2026-12-06   BTC 2026-12-05           8.6971        4.9543         5.1867       3.8076       4.6884            89.57        -8.886        -15.05             0          0.295
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=40)
- mean QLIKE (lower is better): persist 5.780, ewma 1.074, garch 0.821, har 0.991, ens 0.931
- Ensemble better than ewma: one-sided p=0.175 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.241 (non-overlapping n=8)
- VaR95 violations 7/40 (17.5% vs 5%), binomial p=0.003
- status: monitoring only (need 120 matured forecasts, have 40)
### GOLD (N=30)
- mean QLIKE (lower is better): persist 0.599, ewma 0.497, garch 0.541, har 0.513, ens 0.511
- Ensemble better than ewma: one-sided p=0.906 (non-overlapping n=6)
- Ensemble better than persist: one-sided p=0.936 (non-overlapping n=6)
- VaR95 violations 5/30 (16.7% vs 5%), binomial p=0.016
- status: monitoring only (need 120 matured forecasts, have 30)