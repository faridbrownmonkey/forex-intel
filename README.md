# 📈 Forex Intel — XAU, BTC & Alpha Screener

A single-file dashboard tracking gold (XAU/USD), Bitcoin, and major forex pairs alongside an economic calendar and scenario-based market impact modeling — built to run locally without depending on paid data terminals.

## Problem

Cross-referencing gold, crypto, and forex price action against upcoming macro events (PMI, Core PCE, GDP, interest rate decisions) usually means checking several separate sites. This dashboard pulls the pieces I actually check before taking a position into a single local file.

## Features

- **Live price panels** — XAU/USD, BTC/USD, and major pairs (EURUSD, GBPUSD)
- **ATH Distance & Upside Potential** — tracks how far an asset is from all-time high
- **Alpha Score** — scoring system to flag conviction level on a setup
- **Fear & Greed** and **BTC Dominance** indicators for macro crypto sentiment
- **Economic calendar** with local timezone conversion
- **Scenario modals** — bullish/bearish impact modeling for XAU/BTC around news events
- **Position tracker** — entry price, exit/TP price, R:R, and setup notes

## Tech Stack

- Vanilla HTML, CSS, JavaScript — single file, runs locally via `file://` or any static host
- Rule-based fallback logic for when live API calls are unavailable (e.g. CORS restrictions under local file protocol)

## Why I built it this way

Built to combine technical price tracking with a macro-awareness layer — the goal was never to replace a real trading terminal, but to have a fast, personal way to sanity-check a setup against both price structure and the macro calendar before entering a trade.

---

*Part of a series of self-built tools for market research and trading discipline.*
