# TradeLab Simulator

TradeLab is a **local educational paper-trading simulator**. It is not a broker, exchange, investment service, payment gateway, or real trading platform.

## Features
- Responsive trading-terminal style dashboard
- Virtual balance, equity, open positions, and unrealized P/L
- BUY / SELL paper trades and close-position workflow
- BTC/USD, ETH/USD, EUR/USD, and XAU/USD simulated instruments
- Local generated price movement and chart
- Simulated top-ups (QRIS DEMO, bank transfer DEMO, e-wallet DEMO); no QR code is generated and no money is accepted
- Local scenario controls for virtual balance and simulated market prices
- Activity log for scenario changes
- Browser-local persistence with `localStorage`

## Run locally
Open `index.html` in a browser. No build step is required.

## Deploy to Vercel
1. Upload the project files to a GitHub repository.
2. In Vercel, import that repository.
3. Choose **Other** as the framework preset if asked.
4. Leave Build Command and Output Directory empty/default (the root contains `index.html`).
5. Deploy.

`vercel.json` is included for static routing.

## Important limitations
- All data is stored in the current browser using `localStorage`.
- There is no backend, real account system, authentication, payment processing, broker connection, or live market data.
- The scenario panel is intentionally a local demo control, not secure administrator access. Anyone who can open the deployed site can use it in their own browser.
- Never enter real payment details or treat displayed balances/profits as money.
- The interface permanently labels itself as a simulator.
