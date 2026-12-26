# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-25  GOLD 2026-12-24           0.9979        1.6408         1.5695       1.5742       1.5952            25.32        -2.756        -4.849             0          0.710
2026-12-26   BTC 2026-12-24           3.9558        4.1241         4.3376       4.2708       4.2451            81.10        -7.695       -13.033             0          0.288
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=58)
- mean QLIKE (lower is better): persist 7.832, ewma 1.369, garch 1.025, har 1.227, ens 1.172
- Ensemble better than ewma: one-sided p=0.103 (non-overlapping n=12)
- Ensemble better than persist: one-sided p=0.155 (non-overlapping n=12)
- VaR95 violations 8/58 (13.8% vs 5%), binomial p=0.008
- status: monitoring only (need 120 matured forecasts, have 58)
### GOLD (N=43)
- mean QLIKE (lower is better): persist 0.798, ewma 0.459, garch 0.479, har 0.449, ens 0.458
- Ensemble better than ewma: one-sided p=0.743 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.507 (non-overlapping n=9)
- VaR95 violations 5/43 (11.6% vs 5%), binomial p=0.062
- status: monitoring only (need 120 matured forecasts, have 43)