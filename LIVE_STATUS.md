# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-11  GOLD 2026-12-10           0.6974        1.7770         1.6938       1.6693       1.7140            27.21        -2.984        -5.249             0          0.737
2026-12-11   BTC 2026-12-10           5.5871        5.1408         5.3928       4.2245       4.9449            94.47        -9.424       -15.962             0          0.263
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=44)
- mean QLIKE (lower is better): persist 10.181, ewma 1.692, garch 1.223, har 1.547, ens 1.442
- Ensemble better than ewma: one-sided p=0.111 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.161 (non-overlapping n=9)
- VaR95 violations 8/44 (18.2% vs 5%), binomial p=0.001
- status: monitoring only (need 120 matured forecasts, have 44)
### GOLD (N=33)
- mean QLIKE (lower is better): persist 0.599, ewma 0.508, garch 0.540, har 0.507, ens 0.513
- Ensemble better than ewma: one-sided p=0.813 (non-overlapping n=7)
- Ensemble better than persist: one-sided p=0.809 (non-overlapping n=7)
- VaR95 violations 5/33 (15.2% vs 5%), binomial p=0.023
- status: monitoring only (need 120 matured forecasts, have 33)