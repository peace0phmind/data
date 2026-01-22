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

### stocks/ (~18.8K symbols, 26.6M price records, 2011-01-03 to 2026-01-13)

**Tables:**
- `ohlcv`: Open-High-Low-Close-Volume daily price data
  - Primary key: (date, act_symbol)
  - Columns: date, act_symbol, open, high, low, close, volume
  - 26,598,633 records covering 18,808 unique symbols

- `symbol`: Symbol metadata and listing information
  - Primary key: act_symbol
  - Columns: act_symbol, security_name, listing_exchange, market_category, is_etf,
    round_lot_size, is_test_issue, financial_status, cqs_symbol, nasdaq_symbol,
    is_next_shares, last_seen

- `dividend`: Dividend payments
  - Primary key: (act_symbol, ex_date)
  - Columns: act_symbol, ex_date, amount

- `split`: Stock splits with to/for factors
  - Primary key: (act_symbol, ex_date)
  - Columns: act_symbol, ex_date, to_factor, for_factor

### options/ (~2.2K symbols, 98M option records, 2019-02-09 to 2026-01-09)

**Tables:**
- `option_chain`: Options data with Greeks
  - Primary key: (date, act_symbol, expiration, strike, call_put)
  - Columns: date, act_symbol, expiration, strike, call_put, bid, ask, vol,
    delta, gamma, theta, vega, rho
  - 98,180,814 records covering 2,240 unique symbols

- `volatility_history`: Historical and implied volatility metrics
  - Primary key: (date, act_symbol)
  - Columns: date, act_symbol, hv_current, hv_week_ago, hv_month_ago,
    hv_year_high, hv_year_high_date, hv_year_low, hv_year_low_date,
    iv_current, iv_week_ago, iv_month_ago, iv_year_high, iv_year_high_date,
    iv_year_low, iv_year_low_date

### rates/ (~9K records, 1990-01-02 to 2026-01-09)

**Tables:**
- `us_treasury`: Daily US Treasury yield curve rates
  - Primary key: date
  - Columns: date, 1_month, 2_month, 3_month, 6_month, 1_year, 2_year, 3_year,
    5_year, 7_year, 10_year, 20_year, 30_year
  - 8,998 records spanning 36+ years of daily yield curve data

### earnings/ (~7K symbols, 107K earnings records, 2020-01-22 to 2026-02-13)

**Tables:**
- `earnings_calendar`: Earnings announcement dates
- `eps_estimate`: EPS estimates data
- `eps_history`: EPS actuals and history
- `sales_estimate`: Sales/revenue estimates
- `income_statement`: Income statement financials
- `balance_sheet_assets`: Balance sheet - assets
- `balance_sheet_equity`: Balance sheet - equity
- `balance_sheet_liabilities`: Balance sheet - liabilities
- `cash_flow_statement`: Cash flow statement data
- `rank_score`: Ranking metrics and scores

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

All databases are maintained by user **post-no-preference** on Dolthub:
- https://www.dolthub.com/post-no-preference/stocks
- https://www.dolthub.com/post-no-preference/earnings
- https://www.dolthub.com/post-no-preference/options
- https://www.dolthub.com/post-no-preference/rates

**Dolt remote URLs:**
- **stocks**: `https://doltremoteapi.dolthub.com/post-no-preference/stocks`
- **earnings**: `https://doltremoteapi.dolthub.com/post-no-preference/earnings`
- **options**: `https://doltremoteapi.dolthub.com/post-no-preference/options`
- **rates**: `https://doltremoteapi.dolthub.com/post-no-preference/rates`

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

**Update patterns observed:**
- **stocks**: Daily updates for OHLCV data, periodic updates for dividends/splits/symbols
  - Typical commits: "ohlcv 2026-01-13 update", "dividend 2026-01-11 update", etc.
- **options**: Daily option chain updates with volatility data
- **rates**: Daily US Treasury yield curve updates (trading days only)
- **earnings**: Regular earnings calendar and financial statement updates

All commit messages follow the pattern: `<table> YYYY-MM-DD update`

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
- **Decimal precision**:
  - Stock/option prices: `decimal(7,2)` (up to $99,999.99)
  - Volatilities/Greeks: `decimal(5,4)` (high precision for small values)
  - Treasury rates: `decimal(5,2)` (percentage points)
  - Dividends/split factors: `decimal(10,5)` (high precision for ratios)
- **Symbol convention**: Uses `act_symbol` (active symbol) column throughout
- **Date format**: All dates use SQL `date` type (YYYY-MM-DD)
- **No Git here**: These are Dolt repositories, not Git repos
- **Large datasets**: Options database has 98M+ records - queries may take time
