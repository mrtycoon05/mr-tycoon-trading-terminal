# MR. TYCOON TRADING TERMINAL — starter build

This is the first frontend foundation for the requested multi-market platform.

## Included now
- Responsive dark trading workspace with MR. TYCOON branding
- Candlestick chart powered by TradingView Lightweight Charts (open-source library)
- Forex, Gold, Crypto, Indices and Stocks symbol catalogue
- Watchlist and symbol switching
- Timeframe selector UI
- Demo BUY/SELL order ticket with quantity, optional SL/TP
- Demo positions table and close action
- Explicit simulated-data / no-broker warning

## Not connected / not production-ready yet
- Prices and candles are generated demo data, not live quotes.
- Timeframe selector changes the selected UI state; proper server-fed timeframe aggregation is not implemented.
- Login, admin/member roles, subscriptions, database, alert delivery, drawing toolkit, full indicator engine, order routing and broker connections are not yet implemented.
- The demo order ticket does not send real orders or calculate real P/L.
- Do not use this for live trading or real funds.

## Run locally
Requires Node.js 20+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Production architecture to add
- Frontend: React + TypeScript + Lightweight Charts
- Backend: Node.js API + WebSocket market gateway
- Database: PostgreSQL
- Authentication: secure server-side sessions / OAuth
- Roles: owner/admin/member
- Billing: payment provider integration
- Market data: licensed feeds for FX, metals, crypto, equities and indices
- Execution: broker APIs, sandbox first, risk checks and audit logs

## Deployment
This is source code, not a hosted website. Deploy the project to a hosting provider after adding backend services, secrets, market-data licensing and production security. Never put API secrets in frontend code.
