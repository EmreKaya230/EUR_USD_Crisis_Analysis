# EUR/USD Exchange Rate Analysis (2007-2026)

## Project Overview
This project analyzes how major global crises affected the EUR/USD exchange rate 
from 2007 to 2026 using real financial data from Alpha Vantage API.

## Tools & Technologies
- **Python** — Data extraction, cleaning, analysis
- **PostgreSQL** — Data storage and SQL queries
- **Alpha Vantage API** — Real-time financial data
- **Tableau Public** — Interactive dashboard
- **Libraries:** Pandas, Matplotlib, SQLAlchemy, psycopg2

## Key Findings
1. During crisis periods, USD strengthens as investors seek safe haven assets
2. The Ukraine-Russia War was the only crisis to break EUR/USD parity (0.95)
3. Europe's energy dependence is its biggest vulnerability — but improving
4. Volatility ratio is a leading indicator of crisis severity

## Dashboard
🔗 [View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/emre.kaya8517/viz/EUR_USD_Crisis_Analysis_2007_2026/Dashboard1)

## Data Source
- [Alpha Vantage API](https://www.alphavantage.co/)

## Project Structure
```
├── financial_analysis.ipynb  # Main analysis notebook
├── eur_usd_monthly.csv       # Monthly average data
├── eur_usd_crisis.csv        # Crisis period data
├── eur_usd_volatility.csv    # Volatility data
├── eur_usd_covid.csv         # COVID analysis data
├── eur_usd_ukraine.csv       # Ukraine-Russia analysis data
├── eur_usd_hormuz.csv        # Hormuz crisis data
```
