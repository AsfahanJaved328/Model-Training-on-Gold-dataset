# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-12  GOLD 2026-12-11           0.6823         1.723         1.6467       1.6514        1.674            26.57        -2.893        -5.090             0          0.737
2026-12-13   BTC 2026-12-12           4.3831         4.845         5.0357       4.1418        4.690            89.60        -8.884       -15.047             0          0.269
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=46)
- mean QLIKE (lower is better): persist 9.770, ewma 1.620, garch 1.172, har 1.480, ens 1.380
- Ensemble better than ewma: one-sided p=0.109 (non-overlapping n=10)
- Ensemble better than persist: one-sided p=0.158 (non-overlapping n=10)
- VaR95 violations 8/46 (17.4% vs 5%), binomial p=0.002
- status: monitoring only (need 120 matured forecasts, have 46)
### GOLD (N=34)
- mean QLIKE (lower is better): persist 0.601, ewma 0.529, garch 0.558, har 0.523, ens 0.532
- Ensemble better than ewma: one-sided p=0.813 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.809 (non-overlapping n=7)
- VaR95 violations 5/34 (14.7% vs 5%), binomial p=0.026
- status: monitoring only (need 120 matured forecasts, have 34)