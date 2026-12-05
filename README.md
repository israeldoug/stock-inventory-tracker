# Stock room — Inventory Tracker

Live app: [https://israeldoug.github.io/stock-inventory-tracker/](https://israeldoug.github.io/stock-inventory-tracker/)

A polished front-end inventory tracker for tracking notebook and stationery stock: search, category and low-stock filters, quantity steppers, in-place editing, sorting, and low-stock alerts with a shelf-bar chart.

**Live site:** Deployed for GitHub Pages (project site `stock-inventory-tracker`).

## Tech stack

- React 18 + Vite
- Zustand (local store)
- Plain CSS
- Bricolage Grotesque (self-hosted)

This is a **front-end React project with local state only** — no backend, no database. Data lives in the browser via Zustand and resets to the 5-item sample stock with "Reset sample stock".

## Features

- Search, category tabs, and low-stock filter (combined)
- Shelf bar chart (taller = more stock, red = low)
- Add / Edit / Remove items with inline validation
- Quantity steppers and low-stock gauges
- Sort: shelf order, low first, name, most/least stock
- Responsive, with a compact widget view (`?widget=1`)

## Sample data

A4 Hardcover Notebooks (48 / alert 20), Exercise Books (12 / alert 30 — low), A5 Spiral Notebooks (60 / alert 15), White A4 Paper (25 / alert 10), BiC Pens (8 / alert 10 — low). Total: 153 units, 2 low.

## Run locally

```bash
pnpm install
pnpm approve-builds esbuild
pnpm exec vite build --base=/stock-inventory-tracker/
```

Built with Vite (`vite build`). Built with base `/stock-inventory-tracker/` for GitHub Pages project-site deployment.

## Project status

v23 (Dec 2026) — finished and polished front-end portfolio project. Creator: Israel Emoefe.
