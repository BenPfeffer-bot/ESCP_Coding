# US rates desk dashboard

A small pricing and risk tool for US rates, built for the coding project at ESCP Business School. It downloads the Treasury curve, bootstraps discount factors, prices a vanilla interest rate swap and shows its risk.

**[Open the live app](https://escp-rates-project.streamlit.app/)**

![Par rates, zero rates, discount factors and forwards on 7 April 2026](plots/output/curves/00_dashboard_grid.png)

## What it does

| Page | Content |
|---|---|
| Curves | Par rates, zero rates, discount factors and forward rates |
| Pricer | NPV and par rate of a swap: notional, maturity, fixed rate, direction, payment frequency |
| Risk | DV01, convexity, key-rate DV01 ladder, and P&L under parallel shifts from ±50 to ±300 bp |
| History | One maturity through time, and the whole curve on several dates |

Risk is computed by bump and reprice: move the quotes by 1 bp, rebuild the curve, price the swap again.

## Run it

Python 3.11, plus a free API key from [FRED](https://fred.stlouisfed.org/docs/api/api_key.html).

```bash
git clone https://github.com/BenPfeffer-bot/ESCP_Coding.git
cd ESCP_Coding
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "FRED_API_KEY=your_key" > .env
streamlit run src/app/streamlit_app.py
```

The app opens on the last curve stored in the repository. **Refresh data** in the sidebar downloads a new one.

Tests:

```bash
pip install -r requirements-dev.txt
python -m pytest
```

## Data

The curve has ten points, from 3 months to 30 years.

- Yahoo Finance: 3M, 5Y, 10Y, 30Y (`^IRX`, `^FVX`, `^TNX`, `^TYX`)
- FRED constant maturity series: 6M, 1Y, 2Y, 3Y, 7Y, 20Y

A GitHub Actions job saves a snapshot to `db/cache/yields.db` on weekdays. The history starts on 7 April 2026.

## Limits

- Treasury yields stand in for swap rates. A real desk would use SOFR swap quotes.
- The bootstrap pays coupons only at the ten quoted maturities, so the gap from 10Y to 20Y counts as a single period. Long zero rates come out too low. On the 15 December 2026 curve, an annual-pay swap prices about 9 bp under the quoted par rate at 10Y, and about 50 bp under at 20Y and 30Y.
- One curve both projects and discounts. There are no day-count conventions and no calendars, and the swap is always priced on a coupon date.

## Code

```
src/api          market data
src/curves       bootstrap and interpolation (linear, cubic spline, log-linear)
src/instruments  vanilla swap
src/risks        DV01, convexity, key-rate DV01
src/plots        charts
src/app          Streamlit pages
scripts          daily snapshot
tests            unit tests
```
