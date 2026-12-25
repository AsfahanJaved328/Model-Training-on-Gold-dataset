# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-25   BTC 2026-12-23           3.6311        4.0953         4.3147       4.1810       4.1980            80.20        -7.616       -12.899             0           0.29
2026-12-25  GOLD 2026-12-24           0.9979        1.6408         1.5695       1.5742       1.5952            25.32        -2.756        -4.849             0           0.71
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=57)
- mean QLIKE (lower is better): persist 7.955, ewma 1.393, garch 1.042, har 1.248, ens 1.192
- Ensemble better than ewma: one-sided p=0.103 (non-overlapping n=12)
- Ensemble better than persist: one-sided p=0.155 (non-overlapping n=12)
- VaR95 violations 8/57 (14.0% vs 5%), binomial p=0.007
- status: monitoring only (need 120 matured forecasts, have 57)
### GOLD (N=43)
- mean QLIKE (lower is better): persist 0.798, ewma 0.459, garch 0.479, har 0.449, ens 0.458
- Ensemble better than ewma: one-sided p=0.743 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.507 (non-overlapping n=9)
- VaR95 violations 5/43 (11.6% vs 5%), binomial p=0.062
- status: monitoring only (need 120 matured forecasts, have 43)