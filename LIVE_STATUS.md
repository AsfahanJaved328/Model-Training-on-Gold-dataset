# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-19  GOLD 2026-12-18           2.0083        1.8079         1.7263        1.789       1.7747            28.17        -3.037        -5.343             0          0.699
2026-12-20   BTC 2026-12-18           2.6324        4.2351         4.4456        3.911       4.2030            80.30        -7.784       -13.184             0          0.306
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=52)
- mean QLIKE (lower is better): persist 8.698, ewma 1.484, garch 1.094, har 1.340, ens 1.267
- Ensemble better than ewma: one-sided p=0.104 (non-overlapping n=11)
- Ensemble better than persist: one-sided p=0.157 (non-overlapping n=11)
- VaR95 violations 8/52 (15.4% vs 5%), binomial p=0.004
- status: monitoring only (need 120 matured forecasts, have 52)
### GOLD (N=39)
- mean QLIKE (lower is better): persist 0.793, ewma 0.490, garch 0.513, har 0.480, ens 0.490
- Ensemble better than ewma: one-sided p=0.727 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.889 (non-overlapping n=8)
- VaR95 violations 5/39 (12.8% vs 5%), binomial p=0.044
- status: monitoring only (need 120 matured forecasts, have 39)