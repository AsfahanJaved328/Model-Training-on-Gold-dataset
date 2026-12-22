# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-22   BTC 2026-12-20           1.8942        4.0540         4.2741       3.7610       4.0352            77.09        -7.463       -12.640             0          0.311
2026-12-22  GOLD 2026-12-21           1.9681        1.7753         1.6949       1.7654       1.7455            27.71        -2.982        -5.246             0          0.689
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=54)
- mean QLIKE (lower is better): persist 8.385, ewma 1.459, garch 1.086, har 1.311, ens 1.247
- Ensemble better than ewma: one-sided p=0.104 (non-overlapping n=11)
- Ensemble better than persist: one-sided p=0.157 (non-overlapping n=11)
- VaR95 violations 8/54 (14.8% vs 5%), binomial p=0.005
- status: monitoring only (need 120 matured forecasts, have 54)
### GOLD (N=40)
- mean QLIKE (lower is better): persist 0.820, ewma 0.479, garch 0.502, har 0.469, ens 0.479
- Ensemble better than ewma: one-sided p=0.727 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.889 (non-overlapping n=8)
- VaR95 violations 5/40 (12.5% vs 5%), binomial p=0.048
- status: monitoring only (need 120 matured forecasts, have 40)