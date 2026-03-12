# Investment Hub Elite 2026

## Overview
A comprehensive investment management platform built with Streamlit (Python). The app is written primarily in Hebrew and provides AI-powered investment analysis, portfolio management, and market monitoring tools.

## Architecture
- **Framework**: Streamlit (Python)
- **Language**: Python 3.12
- **Database**: SQLite (local) or PostgreSQL (via `DATABASE_URL` env var for production)
- **Entry point**: `app.py`

## Key Modules
- `app.py` — Main Streamlit application entry point
- `config.py` — App configuration, stock lists, symbols
- `logic.py` — Core data fetching logic (`fetch_master_data`)
- `storage.py` — SQLAlchemy-based key-value storage (SQLite locally, PostgreSQL in production)
- `user_manager.py` — User authentication and session management
- `scheduler_agents.py` — Background scheduler for AI agents
- `realtime_data.py` — Real-time market data
- `market_ai.py`, `bull_bear.py`, `crypto_ai.py`, etc. — AI analysis modules

## Running the App
```
streamlit run app.py --server.port 5000 --server.address 0.0.0.0 --server.headless true
```

## Environment Variables
- `DATABASE_URL` — PostgreSQL connection URL (optional; defaults to SQLite)
- `TWELVE_DATA_API_KEY` — API key for Twelve Data market data service
- `TELEGRAM_BOT_TOKEN` — Telegram bot token (optional)

## Asset Classes Covered by Agents
All scheduler agents now cover:
- **מניות ארה"ב** (AAPL, MSFT, GOOGL, TSLA, META, AMZN, NVDA, AMD)
- **בורסת תל אביב** (TEVA.TA, ICL.TA, LUMI.TA, POLI.TA, ENLT.TA)
- **קריפטו** (BTC-USD, ETH-USD, SOL-USD, BNB-USD, XRP-USD)
- **אנרגיה וסחורות** (XLE, USO, UNG, GLD, SLV)
- **מטבעות Forex** (EUR/USD, GBP/USD, USD/JPY, USD/ILS)

## Data Persistence
All agent data is saved to SQLite (local) or PostgreSQL (production) via `storage.py`:
- `val_portfolio` — Value agent positions
- `val_cash_ils` — Value agent cash
- `val_trades_log` — Value agent trade history
- `day_portfolio` — Day agent positions
- `day_cash_ils` — Day agent cash
- `day_trades_log` — Day agent trade history (emoji keys: ⏰, 📌, ↔️, 💰, 📊, 🏷️)

## Dependencies
All Python packages listed in `requirements.txt`. Key packages:
- streamlit, yfinance, pandas, numpy
- scikit-learn, xgboost, lightgbm
- plotly, ta, TA-Lib
- SQLAlchemy, psycopg2-binary
- streamlit-cookies-manager

## Deployment
Configured for autoscale deployment on Replit.
