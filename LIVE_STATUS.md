# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-02  GOLD 2026-12-01           1.8263        2.0276         1.9094       1.7998       1.9145            30.39        -3.399        -5.980             0          0.509
2026-12-02   BTC 2026-12-01           0.8479        2.1267         2.5054       2.2131       2.2875            43.70        -3.826        -6.276             0          0.491
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=36)
- mean QLIKE (lower is better): persist 1.219, ewma 0.490, garch 0.427, har 0.414, ens 0.425
- Ensemble better than ewma: one-sided p=0.175 (non-overlapping n=8)
- Ensemble better than persist: one-sided p=0.241 (non-overlapping n=8)
- VaR95 violations 7/36 (19.4% vs 5%), binomial p=0.002
- status: monitoring only (need 120 matured forecasts, have 36)
### GOLD (N=27)
- mean QLIKE (lower is better): persist 0.595, ewma 0.536, garch 0.590, har 0.565, ens 0.557
- Ensemble better than ewma: one-sided p=0.906 (non-overlapping n=6)
- Ensemble better than persist: one-sided p=0.936 (non-overlapping n=6)
- VaR95 violations 5/27 (18.5% vs 5%), binomial p=0.010
- status: monitoring only (need 120 matured forecasts, have 27)