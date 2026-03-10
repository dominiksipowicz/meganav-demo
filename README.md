# MegaNav Demo

A minimal Next.js demo of a CSS-first mega navigation pattern.

## What it demonstrates

- Server-rendered navigation with client refresh via SWR
- Cached navigation API that can be revalidated independently of page content
- Static product pages with periodic ISR revalidation
- No-layout-shift, progressive-enhancement navigation behavior

## Run locally

```bash
pnpm install
pnpm dev
```

Open `http://localhost:3000`.

## Validate

```bash
pnpm lint
pnpm build
```

## Key files

- `components/MegaNav.tsx` - main mega navigation UI and client refresh logic
- `app/api/navigation/route.ts` - cached navigation API endpoint
