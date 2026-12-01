# SwingRides Frontend

Next.js 16 (App Router + Turbopack) + React 19 + TypeScript web application for SwingRides — covering the public vehicle marketplace, Guest/Renter portal, Host fleet dashboard, and Super Admin console.

## Tech Stack
- **Framework**: Next.js 16 (App Router, Turbopack), React 19, TypeScript
- **Styling & UI**: Tailwind CSS v4, Radix UI, shadcn/ui, Chakra UI Charts, Recharts, Lucide Icons, Motion
- **State & Data**: Redux Toolkit, Axios, Socket.io Client, React Hook Form
- **Integrations**: Stripe (`@stripe/react-stripe-js`), Cloudinary (`next-cloudinary`), Sanity CMS (`next-sanity`), Sentry (`@sentry/nextjs`)

---

## Prerequisites
- **Node.js** 20+ (22 LTS recommended) & **npm**
- Running instance of `SwingRides-Backend` (locally on `http://localhost:3000` or hosted at `https://api.swingrides.com`)

---

## Environment Variables
Copy `.env.example` to `.env.local` and fill in your credentials:

```bash
cp .env.example .env.local
```

See [`.env.example`](./.env.example) for all variables:
- **Backend API**: `NEXT_PUBLIC_BACKEND_URL`, `BACKEND_URL`
- **Stripe**: `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
- **Cloudinary**: `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
- **Sanity CMS**: `NEXT_PUBLIC_SANITY_PROJECT_ID`, `NEXT_PUBLIC_SANITY_DATASET`
- **Sentry**: `NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_AUTH_TOKEN`

---

## Local Development

```bash
npm install
```

When running alongside `SwingRides-Backend` on port `3000`, start the Next.js dev server on port **`3001`** (which matches `FRONTEND_URL=http://localhost:3001` in the backend):

```bash
npx next dev -p 3001
```

Or on the default port (`3000`):

```bash
npm run dev
```

Open `http://localhost:3001` in your browser.

---

## Scripts
| Script | Description |
| --- | --- |
| `npm run dev` | Start Next.js development server (Turbopack) |
| `npm run build` | Build production bundle (`next build`) |
| `npm start` | Start production server (`next start`) |
| `npm run lint` | Run ESLint |

---

## Key App Routes
- `/` — Public marketplace & vehicle search
- `/host/login`, `/host/register` — Host authentication & onboarding
- `/admin/login`, `/admin/*` — Super Admin console
- `/api/upload` — Server-side Cloudinary image upload route
