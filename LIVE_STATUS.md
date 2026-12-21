# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-19  GOLD 2026-12-18           2.0083        1.8079         1.7263       1.7890       1.7747            28.17        -3.037        -5.343             0          0.699
2026-12-21   BTC 2026-12-19           2.3082        4.1670         4.3820       3.8919       4.1518            79.32        -7.669       -12.990             0          0.309
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=53)
- mean QLIKE (lower is better): persist 8.541, ewma 1.468, garch 1.087, har 1.323, ens 1.254
- Ensemble better than ewma: one-sided p=0.104 (non-overlapping n=11)
- Ensemble better than persist: one-sided p=0.157 (non-overlapping n=11)
- VaR95 violations 8/53 (15.1% vs 5%), binomial p=0.005
- status: monitoring only (need 120 matured forecasts, have 53)
### GOLD (N=39)
- mean QLIKE (lower is better): persist 0.793, ewma 0.490, garch 0.513, har 0.480, ens 0.490
- Ensemble better than ewma: one-sided p=0.727 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.889 (non-overlapping n=8)
- VaR95 violations 5/39 (12.8% vs 5%), binomial p=0.044
- status: monitoring only (need 120 matured forecasts, have 39)