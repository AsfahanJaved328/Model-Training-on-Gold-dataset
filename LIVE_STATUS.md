# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-10  GOLD 2026-12-09           1.1181        1.7941         1.7086       1.6848       1.7298            27.46        -3.013        -5.301             0          0.729
2026-12-10   BTC 2026-12-09           5.1192        4.9725         5.1915       4.0832       4.7732            91.19        -9.117       -15.442             0          0.271
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=43)
- mean QLIKE (lower is better): persist 10.411, ewma 1.731, garch 1.251, har 1.574, ens 1.474
- Ensemble better than ewma: one-sided p=0.111 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.161 (non-overlapping n=9)
- VaR95 violations 8/43 (18.6% vs 5%), binomial p=0.001
- status: monitoring only (need 120 matured forecasts, have 43)
### GOLD (N=32)
- mean QLIKE (lower is better): persist 0.583, ewma 0.485, garch 0.521, har 0.491, ens 0.493
- Ensemble better than ewma: one-sided p=0.813 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.809 (non-overlapping n=7)
- VaR95 violations 5/32 (15.6% vs 5%), binomial p=0.020
- status: monitoring only (need 120 matured forecasts, have 32)