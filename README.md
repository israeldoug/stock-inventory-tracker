# Stock Room — Inventory Tracker

A front-end inventory tracker for notebook and stationery stock, with search, filters, quantity steppers, in-place editing and low-stock alerts shown on a shelf-bar chart.

**Live demo:** https://israeldoug.github.io/stock-inventory-tracker/

![Stock Room desktop view](screenshots/desktop.png)

## Features

- Search, category tabs and low-stock filter (combinable)
- Shelf-bar chart — taller bars mean more stock, red means low
- Add, edit and remove items with inline validation
- Quantity steppers and low-stock gauges per item
- Sorting: shelf order, low first, name, most/least stock
- Responsive layout, with a compact widget view (`?widget=1`)

## Tech stack

- React 18 + Vite
- Zustand local store
- Plain CSS, Bricolage Grotesque (self-hosted)

This is a front-end project with local state only — no backend and no database. Data lives in the browser and resets to the sample stock with "Reset sample stock".

Sample stock: 5 items, 153 units total, 2 at or below their alert level.

## About this repository

GitHub Pages serves the production build from the `main` branch (`index.html` + `assets/`), built with Vite base path `/stock-inventory-tracker/`. Open the live demo above to use it.

## Project structure

- `index.html` — deployed app entry
- `assets/` — built JS/CSS served by GitHub Pages
- `screenshots/` — desktop and mobile screenshots

Built by Israel Emoefe.
