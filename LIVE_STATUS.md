# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-04   BTC 2026-12-02           0.9081        2.0853         2.4736       2.2193       2.2651            43.28        -3.752        -6.155             0          0.496
2026-12-04  GOLD 2026-12-03           1.8862        2.0233         1.9122       1.7831       1.9087            30.30        -3.398        -5.978             0          0.504
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=37)
- mean QLIKE (lower is better): persist 1.191, ewma 0.506, garch 0.451, har 0.431, ens 0.444
- Ensemble better than ewma: one-sided p=0.175 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.241 (non-overlapping n=8)
- VaR95 violations 7/37 (18.9% vs 5%), binomial p=0.002
- status: monitoring only (need 120 matured forecasts, have 37)
### GOLD (N=29)
- mean QLIKE (lower is better): persist 0.590, ewma 0.505, garch 0.552, har 0.527, ens 0.521
- Ensemble better than ewma: one-sided p=0.906 (non-overlapping n=6)
- Ensemble better than persist: one-sided p=0.936 (non-overlapping n=6)
- VaR95 violations 5/29 (17.2% vs 5%), binomial p=0.014
- status: monitoring only (need 120 matured forecasts, have 29)