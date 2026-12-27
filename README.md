# NovaStar Stock Analyser

NovaStar is a stock analysis web app for Indian equities (NSE & BSE). It pairs a market overview with an interactive screener, detailed chart pages, and a portfolio tracker, all in a dark "starry" interface.

## Features

- **Market overview** — trending stocks, a scrolling price ticker, and sector highlights on the home page.
- **Live screener** (`/screener`) — search and sort NSE/BSE stocks by price, change, volume, market cap, and P/E, with sparklines.
- **Stock pages** (`/stock/[symbol]`) — candle, line, or area price charts with volume, SMA/EMA, RSI, MACD, and Bollinger Bands over 1W–1Y ranges, plus day-range and valuation stats.
- **Portfolio tracker** (`/portfolio`) — holdings with average price, invested value, current value, total return, and an allocation breakdown.
- **Accounts** (`/login`, `/signup`) — sign-in and registration screens (UI scaffolding, backend not wired yet).

> Stock data in `lib/stock-data.ts` is sample data for the NSE/BSE universe. Swap it for a live market data source (or a backend API) to go beyond the demo dataset.

## Tech stack

- [Next.js 16](https://nextjs.org) (App Router) with React 19 and TypeScript
- [Tailwind CSS](https://tailwindcss.com) + [shadcn/ui](https://ui.shadcn.com) components
- [Recharts](https://recharts.org) for price charts and sparklines
- [lucide-react](https://lucide.dev) icons

## Getting started

```bash
pnpm install
pnpm dev
```

Open <http://localhost:3000>.

```bash
pnpm build && pnpm start   # production build
```

## Project structure

```
app/                 routes: /, /screener, /portfolio, /stock/[symbol], /login, /signup
components/          layout, landing sections, screener, portfolio, chart clients, shadcn/ui
lib/stock-data.ts    sample NSE/BSE stock dataset + helpers
hooks/, styles/      shared hooks and styles
```
