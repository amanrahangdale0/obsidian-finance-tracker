# Obsidian Finance Tracker

<img src="public/brand.png" width="52" height="52" alt="">

[Live demo](https://obsidian-finance-tracker.vercel.app) · [Portfolio entry](https://amanrahangdale.vercel.app/obsidian-finance/)

Obsidian Finance is a personal finance dashboard for tracking income, expenses, and spending by category. It uses seeded transactions and an in-memory data layer for the demo. Use sample data, because edits are reset on reload.

## Local development

```bash
bun install --frozen-lockfile
bun run dev
```

## Checks

```bash
bun run build
bun run lint
```

## Project structure

- `src/routes` defines the pages and routing.
- `src/components` contains the UI.
- `src/lib` contains the demo data and application helpers.
- `src/server.ts` handles SSR errors and serves the app through TanStack Start.


## Rights

This repository is available for portfolio review. See [NOTICE](NOTICE) for attribution and rights.
