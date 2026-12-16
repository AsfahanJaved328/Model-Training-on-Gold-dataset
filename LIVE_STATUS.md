# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-16  GOLD 2026-12-15           1.0995        1.6867         1.6213       1.6705       1.6597            26.35        -2.833        -4.983             0          0.725
2026-12-16   BTC 2026-12-15           2.4092        4.5888         4.8108       3.8337       4.4309            84.65        -8.424       -14.269             0          0.275
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=49)
- mean QLIKE (lower is better): persist 9.203, ewma 1.539, garch 1.121, har 1.399, ens 1.311
- Ensemble better than ewma: one-sided p=0.109 (non-overlapping n=10)
- Ensemble better than persist: one-sided p=0.158 (non-overlapping n=10)
- VaR95 violations 8/49 (16.3% vs 5%), binomial p=0.003
- status: monitoring only (need 120 matured forecasts, have 49)
### GOLD (N=36)
- mean QLIKE (lower is better): persist 0.575, ewma 0.529, garch 0.552, har 0.516, ens 0.527
- Ensemble better than ewma: one-sided p=0.727 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.889 (non-overlapping n=8)
- VaR95 violations 5/36 (13.9% vs 5%), binomial p=0.032
- status: monitoring only (need 120 matured forecasts, have 36)