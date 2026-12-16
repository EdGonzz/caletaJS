# Caleta

[![Live Demo](https://img.shields.io/badge/demo-caleta--kappa.vercel.app-10b981?style=flat-square)](https://caleta-kappa.vercel.app)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-Vanilla%20ES6%2B-f7df1e?style=flat-square&logo=javascript&logoColor=111)](./src)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind%20CSS-v4-38bdf8?style=flat-square&logo=tailwindcss&logoColor=white)](./src/styles/main.css)
[![Tests](https://img.shields.io/badge/tests-129%20passing-22c55e?style=flat-square)](./test)
[![License: MIT](https://img.shields.io/badge/license-MIT-64748b?style=flat-square)](./LICENSE)

**A zero-framework, multi-wallet cryptocurrency portfolio tracker built with Vanilla JavaScript, Tailwind CSS v4, TradingView Lightweight Charts, and a Vercel serverless proxy for CoinGecko.**

> **Live Demo:** **[caleta-kappa.vercel.app](https://caleta-kappa.vercel.app)** — try it immediately in your browser with no setup or sign-up.
>
> **Simulated & Local-Only Disclaimer:** Market prices and exchange metadata are fetched live from CoinGecko, while **all portfolio holdings and transactions are simulated and stored strictly in your browser's `localStorage`**. Caleta does not connect to real wallets or exchange accounts, does not handle real funds, and is not a financial product.

*("Caleta" is Venezuelan Spanish slang for a personal stash or hidden vault—here, each exchange or wallet where you track simulated holdings.)*

---

## Preview

### Portfolio Dashboard
Consolidated KPI cards, interactive portfolio history chart, asset allocation donut, multi-wallet filter pills, and a searchable/sortable holdings table with 7-day sparklines.

![Caleta portfolio dashboard showing KPIs, history chart, allocation donut, and multi-wallet holdings](./docs/assets/dashboard.png)

### Coin Details & Transfer Ledger
Per-asset breakdown across wallets (*caletas*) and a full transaction ledger supporting atomic double-entry transfers, inline editing, and deletion.

![Caleta Bitcoin detail view showing wallet distribution and linked transfer history](./docs/assets/coin-details.png)

---

## What It Does

- **Multi-wallet ("Caletas") organization:** Add exchanges from CoinGecko's directory as wallets, then switch between the consolidated portfolio view (`Caletas`) and individual wallet views.
- **Buy, Sell & Transfer ledger:** Record simulated buys and sells (with optional fees and notes) or transfer balances between wallets using **atomic double-entry records** (`transfer_out` + `transfer_in` linked by a shared `transferId`) with oversell validation and cascade edit/delete.
- **Interactive visualizations:**
  - **KPI grid:** Total Balance, 24h Portfolio Change, Total P&L vs. cost basis, and 24h Top Mover.
  - **History chart:** Interactive area chart powered by TradingView `lightweight-charts` v5 with `1d`, `7d`, `30d`, `90d`, and `1y` timeframes.
  - **Allocation donut:** Live visual breakdown of portfolio weight by token.
  - **Holdings table:** Live search, multi-column sorting, pagination, and 7-day sparklines.
- **Coin detail route (`#/coin/:id`):** Live coin header, net balance stats, per-wallet distribution, and editable transaction history.
- **Rate-limit-friendly pricing:** Manual refresh button with cooldown (no aggressive background polling) and toast notifications for API/network errors.

---

## Architecture & Tech Stack

```mermaid
flowchart LR
    Browser["Browser SPA (Vanilla ES6+ / Hash Router)"]
    Storage[("localStorage (Caletas & Transactions)")]
    Proxy["Vercel Serverless Proxy (/api/coins, /api/coin, /api/coin-history, /api/exchange)"]
    CoinGecko["CoinGecko API v3 (x-cg-demo-api-key)"]

    Browser <--> Storage
    Browser -->|GET /api/*| Proxy
    Proxy -->|Server-side API_KEY + CDN Cache| CoinGecko
```

| Layer | Technology | Notes |
|---|---|---|
| **UI & State** | Vanilla JavaScript (ES6+) | Template-literal pure render functions + explicit `init*` / `cleanup*` lifecycle hooks |
| **Routing** | Custom Hash Router | SPA navigation (`#/`, `#/coin/:id`, `#/about`) with cleanup on route transition |
| **Styling** | Tailwind CSS v4 + PostCSS | Utility-first dark design system compiled via `@tailwindcss/postcss` |
| **Charts** | TradingView Lightweight Charts v5 | Interactive portfolio history chart |
| **Bundler** | Webpack 5 + Babel | Production bundling with content hashing (`dist/`) |
| **API Proxy** | Vercel Serverless Functions (`api/`) | Keeps `API_KEY` server-side, validates query params, enforces timeouts & CDN caching |
| **Quality** | `node --test` + `tsc --noEmit` | 129 unit & API handler tests (native Node runner) + JSDoc static type checking |
| **Package Manager** | `pnpm` | Strict lockfile management |

---

## Notable Engineering Decisions

Full architectural documentation and **31 Architecture Decision Records (ADRs)** live in [`docs/arquitectura/`](./docs/arquitectura/README.md) and [`docs/decisions/`](./docs/decisions/) *(written in Spanish)*. Highlights:

- **Zero-framework SPA with deterministic cleanup ([ADR-002](./docs/decisions/002-arquitectura-sin-framework.md), [ADR-003](./docs/decisions/003-hash-router.md)):** Every interactive module pairs `init*()` with `cleanup*()` invoked by [`src/router/routes.js`](./src/router/routes.js) before rendering the next route, preventing leaked event listeners and orphaned chart instances.
- **Hardened serverless API proxy ([ADR-018](./docs/decisions/018-rate-limit-coingecko-caching.md)):** All CoinGecko requests route through [`api/coins.js`](./api/coins.js), [`api/coin.js`](./api/coin.js), [`api/coin-history.js`](./api/coin-history.js), and [`api/exchange.js`](./api/exchange.js) with `GET`-only method guards (`405`), strict regex allowlists against SSRF (`400`), 8-second `AbortController` timeouts covering response body parsing (`504`), `429` + `Retry-After` forwarding, and Vercel Edge caching (`s-maxage` + `stale-while-revalidate`).
- **Atomic double-entry transfers & centralized balance rule ([ADR-024](./docs/decisions/024-transfer-doble-entrada-atomica.md), [ADR-027](./docs/decisions/027-transfer-id-enlace-cascada.md), [ADR-028](./docs/decisions/028-balance-delta-regla-centralizada.md)):** Transfers write both legs in a single `localStorage` batch linked by `transferId`, and every balance consumer computes deltas through a single `getBalanceDelta()` helper.
- **No automatic polling ([ADR-031](./docs/decisions/031-no-polling-precios-manual.md)) & defensive HTML escaping ([ADR-014](./docs/decisions/014-seguridad-escape-html-xss.md)):** Prices refresh on load or manually with a cooldown to protect CoinGecko Demo quotas, and all dynamic strings interpolated into template literals pass through `escapeHTML()`.

---

## Running Locally

### Prerequisites
- **Node.js** `>= 18.0.0`
- **pnpm** (`corepack enable` or install globally — do not use `npm` or `yarn`)
- A free **[CoinGecko Demo API key](https://www.coingecko.com/en/api)**
- **Vercel CLI** (`pnpm dlx vercel` or `pnpm add -g vercel`) to run the `/api/*` serverless proxy alongside the SPA locally

### Setup

1. **Clone and install dependencies:**
   ```bash
   git clone https://github.com/EdGonzz/caletaJS.git
   cd caletaJS
   pnpm install
   ```

2. **Configure environment variables:**
   Copy `.env.example` to `.env.local` and add your CoinGecko Demo API key:
   ```bash
   cp .env.example .env.local
   ```
   ```env
   API_KEY=your_coingecko_demo_api_key_here
   ```

   > **Security note:** `API_KEY` is read **exclusively on the server** inside `api/*.js` via `process.env.API_KEY` and sent upstream in the `x-cg-demo-api-key` header. `dotenv-webpack` is not used—the key is never bundled into `dist/` or exposed to the browser. Never commit `.env` or `.env.local` (both are gitignored).

3. **Start the full app locally (SPA + `/api/*` serverless routes):**
   ```bash
   pnpm dlx vercel dev
   ```
   Open the local URL printed by Vercel CLI (default `http://localhost:3000`).

### Available Scripts

| Command | Description |
|---|---|
| `pnpm dlx vercel dev` | Runs the full app locally (Webpack build + `/api/*` CoinGecko serverless proxy) |
| `pnpm build` | Builds the production bundle into `dist/` |
| `pnpm test` | Runs all 129 unit & serverless API handler tests via `node --test` |
| `pnpm typecheck` | Runs TypeScript static checks (`tsc --noEmit`) over JSDoc annotations |
| `pnpm start` | Frontend-only Webpack Dev Server (uses `portless`; does not serve `/api/*` serverless routes) |

---

## Known Limitations & Non-Goals

- **Simulated & browser-local storage only:** Holdings and wallets live exclusively in `localStorage`. There is no user authentication, backend database, or cross-device sync—clearing site data erases your portfolio.
- **No live wallet or exchange sync:** Wallets are labels chosen from CoinGecko's exchange directory. Caleta does not connect to exchange APIs, read on-chain addresses, or execute real trades.
- **Mixed UI language:** The app mixes English dashboard headings with Spanish copy, modals, and internal documentation.
- **No real-time WebSockets or background polling:** Prices update on page load and via manual refresh (subject to CoinGecko Demo rate limits and a client-side cooldown).
- **No backup/export yet:** JSON/CSV export and import are not currently implemented.
- **Test coverage scope:** Core storage, transaction logic, chart adapters, and all 4 serverless API handlers are covered by 129 unit tests (`pnpm test`); automated browser E2E tests are planned separately.

---

## Author & Portfolio

Built by **Edwin Contreras** ([@EdGonzz](https://github.com/EdGonzz)).
See more projects and engineering write-ups at **[portfolio-dev-theta-mocha.vercel.app](https://portfolio-dev-theta-mocha.vercel.app)**.

## License

Released under the [MIT License](./LICENSE).
