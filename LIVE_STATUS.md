# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-11-28  GOLD 2026-11-27           3.2189        2.1320         2.0045       1.8142       1.9879            31.56        -3.574        -6.288             0          0.524
2026-11-29   BTC 2026-11-28           1.3356        2.3101         2.6638       2.3077       2.4330            46.48        -4.154        -6.815             0          0.492
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=33)
- mean QLIKE (lower is better): persist 1.257, ewma 0.423, garch 0.334, har 0.334, ens 0.343
- Ensemble better than ewma: one-sided p=0.153 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.203 (non-overlapping n=7)
- VaR95 violations 7/33 (21.2% vs 5%), binomial p=0.001
- status: monitoring only (need 120 matured forecasts, have 33)
### GOLD (N=25)
- mean QLIKE (lower is better): persist 0.637, ewma 0.585, garch 0.641, har 0.605, ens 0.605
- VaR95 violations 5/25 (20.0% vs 5%), binomial p=0.007
- status: monitoring only (need 120 matured forecasts, have 25)