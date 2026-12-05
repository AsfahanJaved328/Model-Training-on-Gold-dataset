# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-05  GOLD 2026-12-04           1.3960        1.9665         1.8601       1.7650       1.8657            29.62        -3.303        -5.810             0          0.703
2026-12-05   BTC 2026-12-04           8.3744        4.9316         5.1518       3.8059       4.6671            89.17        -8.824       -14.947             0          0.297
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=39)
- mean QLIKE (lower is better): persist 3.388, ewma 0.794, garch 0.636, har 0.721, ens 0.692
- Ensemble better than ewma: one-sided p=0.175 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.241 (non-overlapping n=8)
- VaR95 violations 7/39 (17.9% vs 5%), binomial p=0.003
- status: monitoring only (need 120 matured forecasts, have 39)
### GOLD (N=30)
- mean QLIKE (lower is better): persist 0.599, ewma 0.497, garch 0.541, har 0.513, ens 0.511
- Ensemble better than ewma: one-sided p=0.906 (non-overlapping n=6)
- Ensemble better than persist: one-sided p=0.936 (non-overlapping n=6)
- VaR95 violations 5/30 (16.7% vs 5%), binomial p=0.016
- status: monitoring only (need 120 matured forecasts, have 30)