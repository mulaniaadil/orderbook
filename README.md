Real-Time Order Book Visualizer (Binance)
=========================================

A high-performance, real-time order book and recent trades visualizer for Binance spot markets, built with Next.js (App Router) and TypeScript. It connects directly to Binance WebSocket streams for aggregate trades and order book delta updates.

Tech stack
----------
- Next.js (App Router, TypeScript)
- Tailwind CSS
- Lightweight state + batching with React hooks

Getting started
---------------

Prerequisites: Node 18+ and npm.

1. Install dependencies:

```
npm install
```

2. Run the dev server:

```
npm run dev
```

Open `http://localhost:3000` in your browser.

Build for production:

```
npm run build
npm start
```

Features
--------
- Live WebSocket data from Binance for a selected symbol (default `BTC/USDT`).
- Order book:
  - Aggregates delta updates for bids and asks.
  - Correct removal of levels when quantity is 0.
  - Sorted: bids (DESC), asks (ASC).
  - Cumulative totals and visual depth bars per side.
  - Spread display between best ask and best bid.
- Recent trades:
  - Top-50 rolling list of aggregate trades.
  - Price flashes green for market buys and red for market sells.

Implementation notes
--------------------
- The WebSocket hook `useBinanceSocket` combines two Binance streams: `<symbol>@aggTrade` and `<symbol>@depth@100ms`.
- Deltas are accumulated in `Map`s to achieve O(1) updates per level; UI re-renders are throttled via `requestAnimationFrame` to keep the interface smooth under high frequency.
- Trade side is derived from the Binance aggTrade flag `m` (buyer is maker):
  - `m === false` ⇒ taker buy (market buy) ⇒ green
  - `m === true` ⇒ taker sell (market sell) ⇒ red

Design choices
--------------
- Kept dependencies minimal and used React hooks for state and memoization to reduce re-render cost.
- Batched UI updates on animation frames instead of updating on every message to avoid jank.
- Chosen Tailwind for fast, consistent styling.

Live demo
---------
https://orderbook-sooty.vercel.app

Notes
-----
- For production-grade order book accuracy, you would synchronize with a snapshot from the REST API and apply depth diffs using update IDs. Here, real-time delta aggregation keeps the UI highly responsive.
