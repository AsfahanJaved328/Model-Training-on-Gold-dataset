# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-29  GOLD 2026-12-28           0.9040        1.6178         1.5409       1.5435       1.5678            24.89        -2.718        -4.781             0          0.691
2026-12-29   BTC 2026-12-28           2.1969        3.6683         3.9215       3.3243       3.6463            69.66        -6.674       -11.596             0          0.309
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=62)
- mean QLIKE (lower is better): persist 7.378, ewma 1.297, garch 0.978, har 1.164, ens 1.113
- Ensemble better than ewma: one-sided p=0.104 (non-overlapping n=13)
- Ensemble better than persist: one-sided p=0.155 (non-overlapping n=13)
- VaR95 violations 8/62 (12.9% vs 5%), binomial p=0.012
- status: monitoring only (need 120 matured forecasts, have 62)
### GOLD (N=44)
- mean QLIKE (lower is better): persist 0.798, ewma 0.463, garch 0.481, har 0.453, ens 0.462
- Ensemble better than ewma: one-sided p=0.743 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.507 (non-overlapping n=9)
- VaR95 violations 5/44 (11.4% vs 5%), binomial p=0.067
- status: monitoring only (need 120 matured forecasts, have 44)