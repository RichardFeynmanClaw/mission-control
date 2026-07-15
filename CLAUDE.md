# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Commands

```bash
npm install       # node_modules is not committed; required before anything else
npm run dev       # dev server at http://localhost:3000
npm run build     # production build
npm run lint      # ESLint (flat config, eslint-config-next core-web-vitals + typescript)
```

There is no test runner configured.

Per AGENTS.md above: this repo uses Next.js 16.2.6, which post-dates training data. Read the relevant guide in `node_modules/next/dist/docs/` (available after `npm install`) before writing Next.js-specific code.

## Architecture

Single-page operator dashboard ("Mission Control") built with Next.js App Router, React 19, and Tailwind CSS v4. There is exactly one route (`/`); navigation between dashboard sections is client-side state, not Next.js routing.

- `src/app/page.tsx` — client component that owns all navigation state. It exports the `View` union type (`"overview" | "tools" | "agents" | "logs" | "settings"`) and switches between the five view components. Adding a section means extending `View`, adding a case here, and adding an entry to the sidebar nav.
- `src/components/` — flat directory. Layout chrome (`sidebar.tsx`, `top-nav.tsx`) plus one file per view (`overview.tsx`, `tools-view.tsx`, `agents-view.tsx`, `logs-view.tsx`, `settings-view.tsx`). All are client components; sidebar and top-nav consume the `View` type from `@/app/page`.
- All data is hardcoded mock data defined as module-level constants inside each view component. There is no backend, API layer, or data fetching.
- Path alias: `@/*` → `./src/*`.

## Styling

- Dark-only UI: `<html className="dark">` in `layout.tsx`, dark background hardcoded in `globals.css`.
- Design tokens live in `tailwind.config.ts` under the `mc` color namespace (`bg-mc-surface`, `text-mc-text-secondary`, `border-mc-border`, `text-mc-accent`, plus `success`/`warning`/`danger` status colors). Use these tokens rather than raw Tailwind palette colors so the UI stays consistent.
- Custom animations `fade-in` and `slide-in` and a `2xs` font size are also defined in `tailwind.config.ts`.
- Icons come from `lucide-react`; components pass icon components as props (`icon: typeof Activity` pattern in `overview.tsx`).
