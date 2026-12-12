# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-12  GOLD 2026-12-11           0.6823        1.7230         1.6467       1.6514        1.674            26.57        -2.893        -5.090             0          0.737
2026-12-12   BTC 2026-12-11           4.4392        4.9843         5.1987       4.1569        4.801            91.72        -9.137       -15.476             0          0.263
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=45)
- mean QLIKE (lower is better): persist 9.971, ewma 1.655, garch 1.197, har 1.513, ens 1.410
- Ensemble better than ewma: one-sided p=0.111 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.161 (non-overlapping n=9)
- VaR95 violations 8/45 (17.8% vs 5%), binomial p=0.002
- status: monitoring only (need 120 matured forecasts, have 45)
### GOLD (N=34)
- mean QLIKE (lower is better): persist 0.601, ewma 0.529, garch 0.558, har 0.523, ens 0.532
- Ensemble better than ewma: one-sided p=0.813 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.809 (non-overlapping n=7)
- VaR95 violations 5/34 (14.7% vs 5%), binomial p=0.026
- status: monitoring only (need 120 matured forecasts, have 34)