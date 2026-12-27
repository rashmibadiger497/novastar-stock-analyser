# NovaStar Stock Analyser

Stock analysis for Indian equities (NSE & BSE) — interactive charts with technical indicators, a market screener, and a portfolio strategy tester, wrapped in a dark starfield interface.

**Live app:** [v0-novastar.vercel.app](https://v0-novastar.vercel.app)  
**Repository:** [rashmibadiger497/novastar-stock-analyser](https://github.com/rashmibadiger497/novastar-stock-analyser)

| | |
| --- | --- |
| Production | <https://v0-novastar.vercel.app> |
| Hosting | Vercel — project `v0-novastar`, deploys from `main` on every push |
| Framework | Next.js 16 (App Router) · React 19 · TypeScript |
| UI | Tailwind CSS · shadcn/ui · Recharts · lucide-react |

## Features

- **Landing page** (`/`) — animated starfield, hero, feature grid, "Trending Now" list, CTA, a scrolling price ticker, and a sticky header with Products / Tools menus.
- **Market screener** (`/screener`) — search by name or symbol, filter by sector, sort by price, change, volume, market cap, and P/E, with inline sparklines that link into the detail page.
- **Stock pages** (`/stock/[symbol]`) — candle, line, or area price chart over 1W / 1M / 3M / 6M / 1Y, a volume chart, and toggles for SMA, EMA, RSI, MACD, and Bollinger Bands. Quote stats cover open, previous close, volume, market cap (₹ Cr), P/E, day range, and 52-week range. Example: [`/stock/RELIANCE`](https://v0-novastar.vercel.app/stock/RELIANCE).
- **Portfolio & strategy tester** (`/portfolio`) — holdings with quantity, average price, invested value, current value and total return; an allocation pie chart; and a backtester for SMA-crossover, RSI, and MACD strategies reporting total return, win rate, and Sharpe ratio.
- **Accounts** (`/login`, `/signup`) — sign-in and registration screens. The form UI is complete, but submission is not connected to a backend yet.

## Routes

| Route | Description |
| --- | --- |
| `/` | Landing page with hero, features, trending stocks, and ticker |
| `/screener` | Searchable, sortable NSE/BSE stock screener |
| `/stock/[symbol]` | Chart, indicators, and stats for a symbol (e.g. `RELIANCE`, `TCS`) |
| `/portfolio` | Holdings tracker, allocation breakdown, strategy tester |
| `/login` | Log-in screen (UI only) |
| `/signup` | Registration screen (UI only) |

## Tech stack

- **Framework:** [Next.js 16](https://nextjs.org) (App Router, Turbopack in dev) with React 19 and TypeScript 5.7
- **Styling:** Tailwind CSS 3.4, CSS design tokens in `app/globals.css`, `tailwindcss-animate`
- **Components:** [shadcn/ui](https://ui.shadcn.com) over Radix UI primitives, `lucide-react` icons, `sonner` toasts
- **Charts:** [Recharts](https://recharts.org) for price charts, sparklines, and the allocation pie
- **Forms:** `react-hook-form` with `zod`
- **Fonts:** Inter (sans) and JetBrains Mono (mono) via `next/font/google`

## Getting started

Requires Node.js 20.9+ and pnpm.

```bash
pnpm install
pnpm dev        # http://localhost:3000
```

```bash
pnpm build      # production build
pnpm start      # serve the production build
pnpm lint       # next lint
```

No environment variables are required — the app runs entirely from the bundled dataset.

## Project structure

```
app/
  page.tsx                 landing page
  screener/page.tsx        market screener
  stock/[symbol]/page.tsx  stock detail and charts
  portfolio/page.tsx       portfolio tracker and strategy tester
  login/, signup/          auth screens
  layout.tsx, globals.css  root layout, fonts, design tokens
components/
  landing/                 hero, features, trending, CTA sections
  screener/                screener client (search, filters, sorting)
  stock/                   chart client (candles, volume, indicators)
  portfolio/               portfolio and strategy tester client
  auth/                    login / signup form
  ui/                      shadcn/ui primitives
  header.tsx, footer.tsx, market-ticker.tsx, star-background.tsx
lib/
  stock-data.ts            sample dataset, candle generator, indicators (SMA, EMA, RSI, MACD, Bollinger), formatters
  utils.ts                 cn() class helper
hooks/                     use-mobile, use-toast
public/                    static assets
```

## Data and limitations

- **Sample data only.** `lib/stock-data.ts` holds 15 NSE/BSE stocks and generates candle history locally, so prices, sparklines, and charts are illustrative and change on refresh. They are not live market quotes.
- **No backend.** Auth forms are UI-only (`handleSubmit` in `components/auth/auth-form.tsx` is a placeholder), and portfolio holdings live in client state without persistence.

## Deployment

The app is deployed on Vercel at <https://v0-novastar.vercel.app>. The Vercel project `v0-novastar` is linked to this repository's `main` branch, so pushing to `main` triggers a production deployment.

## Roadmap

- Replace the sample dataset with a live NSE/BSE market-data feed behind `lib/stock-data.ts`
- Connect `/login` and `/signup` to a real auth backend and persist portfolios per user
- Move indicator computation server-side and cache quote data

## Contributors

- **Rashmi Badiger** — [@rashmibadiger497](https://github.com/rashmibadiger497) · author and maintainer

## Disclaimer

NovaStar is an educational project. Nothing shown in the app or this repository is investment advice.
