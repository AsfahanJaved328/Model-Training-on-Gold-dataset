# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-12  GOLD 2026-12-11           0.6823        1.7230         1.6467       1.6514       1.6740            26.57        -2.893        -5.090             0          0.737
2026-12-14   BTC 2026-12-13           4.3820        4.6974         4.8726       4.1276       4.5769            87.44        -8.613       -14.589             0          0.275
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=47)
- mean QLIKE (lower is better): persist 9.573, ewma 1.586, garch 1.148, har 1.449, ens 1.351
- Ensemble better than ewma: one-sided p=0.109 (non-overlapping n=10)
- Ensemble better than persist: one-sided p=0.158 (non-overlapping n=10)
- VaR95 violations 8/47 (17.0% vs 5%), binomial p=0.002
- status: monitoring only (need 120 matured forecasts, have 47)
### GOLD (N=34)
- mean QLIKE (lower is better): persist 0.601, ewma 0.529, garch 0.558, har 0.523, ens 0.532
- Ensemble better than ewma: one-sided p=0.813 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.809 (non-overlapping n=7)
- VaR95 violations 5/34 (14.7% vs 5%), binomial p=0.026
- status: monitoring only (need 120 matured forecasts, have 34)