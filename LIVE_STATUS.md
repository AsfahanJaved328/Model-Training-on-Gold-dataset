# Live status v3 (paper tracking, not advice)

## Latest forecasts (daily vol %)

```
  run_date asset  data_date  vol_persist_pct  vol_ewma_pct  vol_garch_pct  vol_har_pct  vol_ens_pct  ens_ann_vol_pct  var95_1d_pct  var99_1d_pct  above_sma200  invvol_weight
2026-12-23   BTC 2026-12-21           2.3373        4.0037         4.2255       3.8899       4.0421            77.22        -7.374       -12.490             0          0.308
2026-12-23  GOLD 2026-12-22           1.9123        1.7320         1.6541       1.7562       1.7147            27.22        -2.909        -5.118             0          0.692
```

## Out-of-sample evaluation (matured forecasts)

### BTC (N=55)
- mean QLIKE (lower is better): persist 8.232, ewma 1.442, garch 1.077, har 1.293, ens 1.234
- Ensemble better than ewma: one-sided p=0.104 (non-overlapping n=11)
- Ensemble better than persist: one-sided p=0.157 (non-overlapping n=11)
- VaR95 violations 8/55 (14.5% vs 5%), binomial p=0.006
- status: monitoring only (need 120 matured forecasts, have 55)
### GOLD (N=41)
- mean QLIKE (lower is better): persist 0.823, ewma 0.468, garch 0.491, har 0.459, ens 0.468
- Ensemble better than ewma: one-sided p=0.743 (non-overlapping n=9)
- Ensemble better than persist: one-sided p=0.507 (non-overlapping n=9)
- VaR95 violations 5/41 (12.2% vs 5%), binomial p=0.053
- status: monitoring only (need 120 matured forecasts, have 41)