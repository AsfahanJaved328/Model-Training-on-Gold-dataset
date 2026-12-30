# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-29   BTC 2026-12-28           2.1969        3.6683         3.9215       3.3243       3.6463            69.66        -6.674       -11.596             0          0.309
2026-12-30  GOLD 2026-12-29           0.8882        1.5909         1.5113       1.5470       1.5501            24.61        -2.672        -4.701             0          0.694
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=62)
- mean QLIKE (lower is better): persist 7.378, ewma 1.297, garch 0.978, har 1.164, ens 1.113
- Ensemble better than ewma: one-sided p=0.104 (non-overlapping n=13)
- Ensemble better than persist: one-sided p=0.155 (non-overlapping n=13)
- VaR95 violations 8/62 (12.9% vs 5%), binomial p=0.012
- status: monitoring only (need 120 matured forecasts, have 62)
### GOLD (N=45)
- mean QLIKE (lower is better): persist 0.797, ewma 0.467, garch 0.483, har 0.457, ens 0.465
- Ensemble better than ewma: one-sided p=0.743 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.507 (non-overlapping n=9)
- VaR95 violations 5/45 (11.1% vs 5%), binomial p=0.073
- status: monitoring only (need 120 matured forecasts, have 45)