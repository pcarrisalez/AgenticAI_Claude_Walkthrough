# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — start the Vite dev server at http://localhost:5173
- `npm run build` — production build to `dist/`
- `npm run preview` — serve the production build locally
- `npm run lint` — run ESLint over all `.js`/`.jsx` files

There is no test runner configured in this project.

## Architecture

This is a single-page React 19 app scaffolded with Vite (`@vitejs/plugin-react`). The entire application is one component:

- `src/main.jsx` — entry point; mounts `<App />` in React `StrictMode` into `#root`.
- `src/App.jsx` — the whole app. All state (`transactions` plus the form fields and filter selectors) lives here in `useState`; there are no other components, no router, and no backend. Transactions are seeded in-memory and are **not persisted** — a page reload resets them.

Derived values (`totalIncome`, `totalExpenses`, `balance`, `filteredTransactions`) are recomputed inline on each render from the `transactions` array and the filter state. The `categories` list is a hardcoded array driving both the add-transaction form and the filter dropdowns.

## Context

This is the starter project for a Claude Code course (see README). It **intentionally ships with bugs, poor UI, and messy code** that are fixed over the course of the lessons — treat existing rough edges as the subject matter, not as invariants to preserve.

One such bug: `amount` is stored as a **string** (both in the seed data and in `handleSubmit`), so the `reduce(... sum + t.amount, 0)` calls in the income/expense totals perform string concatenation rather than numeric addition. Convert with `Number(t.amount)` when doing math on amounts.

## Linting notes

ESLint is flat-config (`eslint.config.js`) with the recommended JS, React Hooks, and React Refresh rulesets. `no-unused-vars` is customized to ignore identifiers matching `^[A-Z_]` (constants/components). `dist/` is ignored.
