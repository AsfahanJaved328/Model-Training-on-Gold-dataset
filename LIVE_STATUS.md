# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-01  GOLD 2026-11-30           2.4492        2.0745         1.9519       1.8092       1.9483            30.93        -3.478        -6.118             0          0.511
2026-12-01   BTC 2026-11-30           0.8499        2.1932         2.5648       2.2276       2.3346            44.60        -3.946        -6.472             0          0.489
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=35)
- mean QLIKE (lower is better): persist 1.243, ewma 0.469, garch 0.398, har 0.391, ens 0.400
- Ensemble better than ewma: one-sided p=0.153 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.203 (non-overlapping n=7)
- VaR95 violations 7/35 (20.0% vs 5%), binomial p=0.002
- status: monitoring only (need 120 matured forecasts, have 35)
### GOLD (N=26)
- mean QLIKE (lower is better): persist 0.602, ewma 0.555, garch 0.612, har 0.586, ens 0.578
- Ensemble better than ewma: one-sided p=0.906 (non-overlapping n=6)
- Ensemble better than persist: one-sided p=0.936 (non-overlapping n=6)
- VaR95 violations 5/26 (19.2% vs 5%), binomial p=0.009
- status: monitoring only (need 120 matured forecasts, have 26)