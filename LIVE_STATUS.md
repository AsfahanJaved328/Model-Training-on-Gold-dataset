# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-16   BTC 2026-12-15           2.4092        4.5888         4.8108       3.8337       4.4309            84.65        -8.424       -14.269             0          0.275
2026-12-17  GOLD 2026-12-16           1.6296        1.7633         1.6873       1.7167       1.7227            27.35        -2.957        -5.202             0          0.716
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=49)
- mean QLIKE (lower is better): persist 9.203, ewma 1.539, garch 1.121, har 1.399, ens 1.311
- Ensemble better than ewma: one-sided p=0.109 (non-overlapping n=10)
- Ensemble better than persist: one-sided p=0.158 (non-overlapping n=10)
- VaR95 violations 8/49 (16.3% vs 5%), binomial p=0.003
- status: monitoring only (need 120 matured forecasts, have 49)
### GOLD (N=37)
- mean QLIKE (lower is better): persist 0.570, ewma 0.515, garch 0.537, har 0.502, ens 0.513
- Ensemble better than ewma: one-sided p=0.727 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.889 (non-overlapping n=8)
- VaR95 violations 5/37 (13.5% vs 5%), binomial p=0.036
- status: monitoring only (need 120 matured forecasts, have 37)