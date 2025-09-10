# Payroll Automation (Next.js)

Timesheet processing app that consolidates Excel workbooks (site/travel/overtime), validates employees and regions against Xero, supports human-in-the-loop name confirmation, and prepares draft timesheets for Xero Payroll (UK).

## Tech stack
- App: Next.js 14 (App Router), React 18, TypeScript
- UI: Tailwind CSS, shadcn/ui, Radix UI, Lucide icons
- Data: TanStack Query, React Hook Form, Zod
- APIs: Next.js Route Handlers under `app/api/*`
- Xero: `xero-node` SDK, OAuth 2.0 with refresh + CSRF state, Accounting Tracking (Regions), Payroll UK (employees, pay items)
- DB (optional): PostgreSQL (Neon) via Drizzle ORM; dev falls back to in‑memory storage

## Prerequisites
- Node.js 20+
- npm 9+ (or pnpm/yarn)

## Environment
Create `.env.local` in project root:
```
XERO_CLIENT_ID=your_client_id
XERO_CLIENT_SECRET=your_client_secret
XERO_REDIRECT_URI=http://localhost:5174/xero-callback
# Optional DB
# DATABASE_URL=postgres://user:pass@host:port/db
```

## Install & run (dev)
```
npm install
npm run dev
```
- Dev server: `http://localhost:5174`
- If the port is busy (EADDRINUSE):
  - macOS/Linux: `lsof -ti tcp:5174 | xargs kill -9`
  - Windows (PowerShell): `Get-Process -Id (Get-NetTCPConnection -LocalPort 5174).OwningProcess | Stop-Process -Force`
  - Or run a different port: `npm run dev -- -p 3000`
- If you see “Configuring Next.js via 'next.config.ts' is not supported”, ensure only `next.config.mjs` exists (this repo includes it).

## Build & start (prod)
```
npm run build
npm run start
```

## Project structure
- `app/` – Next.js app router pages, layouts, providers
- `app/api/*` – API routes (processing, results, xero auth/status/post)
- `client/src/components` – UI components reused in the Next.js app
- `server/` – Auth manager, storage, validation helpers used by API routes
- `shared/` – Shared schema/types

## Xero connection (UK Payroll)
1) In the app, click “Connect to Xero” and approve scopes:
   `offline_access payroll.employees.read payroll.timesheets accounting.settings payroll.settings`
2) Upload your workbooks and Process.
3) Review any fuzzy matches/regions; confirm or map as needed.
4) Submit to Xero. The API prepares payloads and validates employees, regions, and earnings rates.

Troubleshooting earnings rates:
- Ensure Payroll → Settings → Pay Items → Earnings include at least:
  - “Regular Hours” (Rate per Unit)
  - “Overtime Hours” (Hours / 1.5x etc.)
- If auto-detection fails, set defaults in the Results panel (enter exact names or IDs) and Save.

## Notes
- Dev uses in‑memory storage when `DATABASE_URL` is not set.
- Theme preference persists via localStorage.