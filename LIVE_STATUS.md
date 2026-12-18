# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-18   BTC 2026-12-16           2.4215        4.4511         4.6617       3.8136       4.3239            82.61        -8.172       -13.841             0          0.297
2026-12-18  GOLD 2026-12-17           1.8884        1.8242         1.7398       1.7805       1.7818            28.29        -3.065        -5.393             0          0.703
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=50)
- mean QLIKE (lower is better): persist 9.029, ewma 1.522, garch 1.114, har 1.380, ens 1.298
- Ensemble better than ewma: one-sided p=0.109 (non-overlapping n=10)
- Ensemble better than persist: one-sided p=0.158 (non-overlapping n=10)
- VaR95 violations 8/50 (16.0% vs 5%), binomial p=0.003
- status: monitoring only (need 120 matured forecasts, have 50)
### GOLD (N=38)
- mean QLIKE (lower is better): persist 0.669, ewma 0.502, garch 0.524, har 0.490, ens 0.500
- Ensemble better than ewma: one-sided p=0.727 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.889 (non-overlapping n=8)
- VaR95 violations 5/38 (13.2% vs 5%), binomial p=0.040
- status: monitoring only (need 120 matured forecasts, have 38)