# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — start the Vite dev server at http://localhost:5173
- `npm run build` — production build to `dist/`
- `npm run preview` — serve the production build locally
- `npm run lint` — run ESLint over all `.js`/`.jsx` files

There is no test runner configured in this project.

## Architecture

This is a single-page React 19 app scaffolded with Vite (`@vitejs/plugin-react`). There is no router and no backend.

- `src/main.jsx` — entry point; mounts `<App />` in React `StrictMode` into `#root`.
- `src/App.jsx` — the container. Owns the `transactions` state (seeded in-memory, **not persisted** — a page reload resets them), the hardcoded `categories` list, and an `addTransaction` callback. It composes the three child components below and passes data down via props.
- `src/Summary.jsx` — receives `transactions`; computes `totalIncome`, `totalExpenses`, and `balance` internally and renders the summary cards.
- `src/TransactionForm.jsx` — receives `categories` and an `onAdd` callback; owns its own form-input state (`description`, `amount`, `type`, `category`) locally and calls `onAdd` with a new transaction on submit.
- `src/TransactionList.jsx` — receives `transactions` and `categories`; owns its own `filterType`/`filterCategory` state locally and derives the filtered rows it renders.

Architectural convention: each child component keeps the state that only concerns it (form inputs, list filters) local, while shared state (`transactions`) is lifted to `App` and flows down as props. When adding features, follow this split rather than centralizing all state in `App`.

## Context

This is the starter project for a Claude Code course (see README). It **intentionally ships with bugs, poor UI, and messy code** that are fixed over the course of the lessons — treat existing rough edges as the subject matter, not as invariants to preserve.

Note that `amount` is stored as a **string** (both in the seed data and in the form's new transactions). The totals in `Summary.jsx` coerce with `Number(t.amount)` before summing — do the same anywhere else you do math on amounts, since a bare `+` would concatenate.

## Linting notes

ESLint is flat-config (`eslint.config.js`) with the recommended JS, React Hooks, and React Refresh rulesets. `no-unused-vars` is customized to ignore identifiers matching `^[A-Z_]` (constants/components). `dist/` is ignored.
