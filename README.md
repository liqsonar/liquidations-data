# Crypto futures liquidations — daily data

[![Crypto liquidations 24h](https://liqsonar.com/badge/liquidations.svg?style=flat)](https://liqsonar.com/liquidations)

Daily totals of forced liquidations on USDT-margined perpetual futures on **Binance, Bybit and OKX**, by UTC day, exchange and coin. Collected by [LiqSonar](https://liqsonar.com) from the liquidation orders each exchange publishes.

- **Live file (updated hourly, last 90 complete days):** https://liqsonar.com/data/liquidations-daily.csv
- **Snapshot in this repository:** [`data/liquidations-daily.csv`](data/liquidations-daily.csv)
- **License:** [CC BY 4.0](LICENSE) — free to use, share and adapt, including commercially, with credit to LiqSonar and a link to liqsonar.com.

## Columns

| Column | Meaning |
|---|---|
| `date` | UTC day, `YYYY-MM-DD` |
| `exchange` | `Binance`, `Bybit` or `OKX` |
| `coin` | Base asset, e.g. `BTC`; multiplier prefixes such as `1000PEPE` are removed (`PEPE`) |
| `long_usd` | Value of liquidated long positions, USD |
| `short_usd` | Value of liquidated short positions, USD |
| `total_usd` | `long_usd + short_usd` |
| `count` | Number of liquidation orders |

Rows with less than $1,000 liquidated in a day are left out.

## Things to know

- Exchanges do not publish every liquidation in their public feeds. Binance, for example, sends at most one liquidation per contract per second. Treat the totals as a lower bound; totals from other sources that cover more exchanges or use other feeds will differ.
- Collection started on 2026-10-02, so that day is incomplete.
- Live 24-hour numbers by coin: https://liqsonar.com/liquidations · numbers for journalists: https://liqsonar.com/press

## Quick start

```python
import pandas as pd

df = pd.read_csv("https://liqsonar.com/data/liquidations-daily.csv", parse_dates=["date"])
daily = df.groupby("date")[["long_usd", "short_usd"]].sum()
print(daily.tail())
```

## Citation

> LiqSonar, crypto futures liquidations daily data, https://liqsonar.com, CC BY 4.0.

Questions or a custom cut (hourly, one coin, one exchange): hello@liqsonar.com
