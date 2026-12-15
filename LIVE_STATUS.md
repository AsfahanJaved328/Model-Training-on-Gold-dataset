# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-15  GOLD 2026-12-14           0.9428        1.7081         1.6347       1.6653       1.6696            26.50        -2.867        -5.045             0          0.726
2026-12-15   BTC 2026-12-14           3.7827        4.6611         4.8686       4.0042       4.5263            86.48        -8.552       -14.486             0          0.274
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=48)
- mean QLIKE (lower is better): persist 9.377, ewma 1.556, garch 1.128, har 1.419, ens 1.325
- Ensemble better than ewma: one-sided p=0.109 (non-overlapping n=10)
- Ensemble better than persist: one-sided p=0.158 (non-overlapping n=10)
- VaR95 violations 8/48 (16.7% vs 5%), binomial p=0.002
- status: monitoring only (need 120 matured forecasts, have 48)
### GOLD (N=35)
- mean QLIKE (lower is better): persist 0.590, ewma 0.533, garch 0.559, har 0.523, ens 0.533
- Ensemble better than ewma: one-sided p=0.813 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.809 (non-overlapping n=7)
- VaR95 violations 5/35 (14.3% vs 5%), binomial p=0.029
- status: monitoring only (need 120 matured forecasts, have 35)