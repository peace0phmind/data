# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Data Directory Overview

This directory contains financial market data stored as **Dolt databases** (Git-like version control for data). Each subdirectory is a separate Dolt repository synchronized with Dolthub.

### Dolt Database Structure

```
/home/mind/quant/data/
├── stocks/      # US stock price data (OHLCV, dividends, splits)
├── earnings/    # Earnings data and financial statements
├── options/     # Options chain data and volatility metrics
└── rates/       # US Treasury yield curve data
```

Each database uses Git-like commands: `dolt status`, `dolt log`, `dolt pull`, `dolt push`, etc.

---

## Database Schemas

### stocks/ (22K+ symbols, 26M+ price records)

**Tables:**
- `ohlcv`: Open-High-Low-Close-Volume with composite primary key (date, act_symbol)
- `symbol`: Symbol metadata (exchange, market cap category, ETF status)
- `dividend`: Dividend payments by symbol and ex-date
- `split`: Stock splits with to/for factors

### options/

**Tables:**
- `option_chain`: Options data with Greeks (delta, gamma, theta, vega, rho)
  - Primary key: (date, act_symbol, expiration, strike, call_put)
- `volatility_history`: Historical and implied volatility metrics
  - Includes year high/low with dates for both HV and IV

### rates/

**Tables:**
- `us_treasury`: Daily US Treasury yield curve rates
  - Maturities: 1/2/3/6 month, 1/2/3/5/7/10/20/30 year

### earnings/

**Tables:**
- `earnings_calendar`: Earnings announcement dates
- `eps_estimate`, `eps_history`: EPS estimates and actuals
- `sales_estimate`: Sales/revenue estimates
- `income_statement`, `balance_sheet_*`, `cash_flow_statement`: Financial statements
- `rank_score`: Ranking metrics

---

## Dolt Commands

### Working with Dolt Databases

```bash
# Navigate to a specific database first
cd /home/mind/quant/data/stocks  # or earnings/, options/, rates/

# Check database status
dolt status

# View commit history
dolt log -n 10

# Pull latest data from Dolthub
dolt pull

# Query data
dolt sql -q "SELECT * FROM ohlcv WHERE act_symbol='AAPL' ORDER BY date DESC LIMIT 10"

# Show tables
dolt sql -q "SHOW TABLES"

# Describe table structure
dolt sql -q "DESCRIBE ohlcv"
```

### Remote Repositories (Dolthub)

- **stocks**: https://doltremoteapi.dolthub.com/post-no-preference/stocks
- **earnings**: https://doltremoteapi.dolthub.com/post-no-preference/earnings
- **options**: https://doltremoteapi.dolthub.com/post-no-preference/options
- **rates**: https://doltremoteapi.dolthub.com/post-no-preference/rates

---

## Data Access Patterns

### Querying Stock Data

```bash
cd /home/mind/quant/data/stocks

# Get latest price for a symbol
dolt sql -q "SELECT * FROM ohlcv WHERE act_symbol='AAPL' ORDER BY date DESC LIMIT 1"

# Get price history for date range
dolt sql -q "SELECT * FROM ohlcv WHERE act_symbol='AAPL' AND date >= '2024-01-01' ORDER BY date"

# Check symbol info
dolt sql -q "SELECT * FROM symbol WHERE act_symbol='AAPL'"
```

### Querying Options Data

```bash
cd /home/mind/quant/data/options

# Get option chain for specific date
dolt sql -q "SELECT * FROM option_chain WHERE act_symbol='AAPL' AND date='2024-01-15'"

# Get volatility data
dolt sql -q "SELECT * FROM volatility_history WHERE act_symbol='AAPL' ORDER BY date DESC LIMIT 30"
```

### Querying Treasury Rates

```bash
cd /home/mind/quant/data/rates

# Get latest yield curve
dolt sql -q "SELECT * FROM us_treasury ORDER BY date DESC LIMIT 1"

# Get historical rates for specific maturity
dolt sql -q "SELECT date, 10_year FROM us_treasury WHERE date >= '2024-01-01' ORDER BY date"
```

---

## Data Updates

The databases are updated daily via automated processes. Check commit logs for update frequency:

```bash
cd /home/mind/quant/data/stocks
dolt log --oneline -n 5
```

Typical commit messages follow the pattern: `<table> YYYY-MM-DD update`

---

## Integration with Qlib

When using Qlib for quantitative analysis, this data directory serves as the source for:

1. **Stock price data**: Used for factor calculation and backtesting
2. **Corporate actions**: Dividends and splits for price adjustment
3. **Fundamentals**: Earnings and financial statements for factor mining

Qlib typically processes data into its own format in `~/.qlib/qlib_data/cn_data` or similar.

---

## Key Notes

- **Always `cd` into the specific database directory** before running Dolt commands
- **Primary keys are composite** in most tables (e.g., date + symbol)
- **Decimal precision**: Prices use `decimal(7,2)`, volatilities use `decimal(5,4)`
- **Symbol convention**: Uses `act_symbol` (active symbol) column throughout
- **Date format**: All dates use SQL `date` type (YYYY-MM-DD)
- **No Git here**: These are Dolt repositories, not Git repos
