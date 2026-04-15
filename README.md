# Full Stack Next.js App

This example combines a React frontend with Next.js API routes for a deployable full-stack app.

## Features

- `Next.js` frontend + API routes
- Environment variable support (`.env.local` / `.env.example`)
- Bundle optimization with `swcMinify` and `optimizeCss`
- Ready for Vercel and Render deployment

## Run locally

1. Copy `.env.example` to `.env.local`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run development server:
   ```bash
   npm run dev
   ```

## Deploy

- Vercel: import the repository and use the existing `package.json`
- Render: use `render.yaml` or configure a Node web service with `npm run build` and `npm run start`

## Environment variables

- `NEXT_PUBLIC_APP_NAME` — public app title
- `HELLO_MESSAGE` — message returned by API
- `NEXT_PUBLIC_API_BASE_URL` — default `/api`
