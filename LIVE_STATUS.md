# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2027-01-01  GOLD 2026-12-31           1.1916        1.5705         1.5080       1.5198       1.5330            24.34        -2.640        -4.644             0          0.688
2027-01-01   BTC 2026-12-31           2.0337        3.5097         3.7744       3.2744       3.5254            67.35        -6.403       -11.126             0          0.312
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=64)
- mean QLIKE (lower is better): persist 7.180, ewma 1.291, garch 0.984, har 1.163, ens 1.114
- Ensemble better than ewma: one-sided p=0.104 (non-overlapping n=13)
- Ensemble better than persist: one-sided p=0.155 (non-overlapping n=13)
- VaR95 violations 8/64 (12.5% vs 5%), binomial p=0.014
- status: monitoring only (need 120 matured forecasts, have 64)
### GOLD (N=47)
- mean QLIKE (lower is better): persist 0.781, ewma 0.464, garch 0.477, har 0.454, ens 0.461
- Ensemble better than ewma: one-sided p=0.723 (non-overlapping n=10)
- Ensemble better than persist: one-sided p=0.454 (non-overlapping n=10)
- VaR95 violations 5/47 (10.6% vs 5%), binomial p=0.085
- status: monitoring only (need 120 matured forecasts, have 47)