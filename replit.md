# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── bookmyshow/         # CineBook React + Vite frontend
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts (seed.ts, etc.)
├── pnpm-workspace.yaml     # pnpm workspace
├── tsconfig.base.json      # Shared TS options
├── tsconfig.json           # Root TS project references
└── package.json            # Root package with hoisted devDeps
```

## CineBook - Movie Ticket Booking App

A full-featured movie ticket booking website inspired by BookMyShow.

### Features
- Beautiful dark cinema-themed UI with red accent colors
- Movie browsing with real TMDB poster images
- Hero banner with featured movie
- Now Showing / Coming Soon sections
- Filter by genre, language
- Movie detail page with show timings grouped by theatre
- Interactive seat selection map (Regular/Premium/VIP)
- User auth (signup/login with JWT-style token)
- Booking confirmation with booking code
- My Bookings page with cancellation support
- Admin dashboard with analytics/charts

### Test Credentials
- Admin: admin@cinebook.com / admin123
- User: john@example.com / john123

### Data
- 14 movies (11 now showing, 3 coming soon) with real TMDB poster URLs
- 8 theatres across Mumbai, Pune, Bangalore, Chennai, Delhi
- 693 shows with complete seat maps (13 rows × 14 seats = 182 seats/show)

## API Routes

- `GET /api/movies` - List movies (filter by genre, language, status, search)
- `GET /api/movies/:id` - Movie detail
- `GET /api/theatres` - List theatres
- `GET /api/shows?movieId=` - Shows for a movie
- `GET /api/shows/:id` - Show with seats
- `POST /api/bookings` - Create booking
- `GET /api/bookings` - User bookings
- `POST /api/bookings/:id/cancel` - Cancel booking
- `POST /api/auth/signup` - Register
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Current user
- `GET /api/reviews?movieId=` - Movie reviews
- `POST /api/reviews` - Submit review
- `GET /api/admin/stats` - Admin analytics

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references.

## Packages

### `artifacts/api-server` (`@workspace/api-server`)

Express 5 API server. Routes in `src/routes/`.

- Depends on: `@workspace/db`, `@workspace/api-zod`

### `artifacts/bookmyshow` (`@workspace/bookmyshow`)

React + Vite frontend. Dark cinema theme, BookMyShow-inspired.

- Libraries: framer-motion, recharts, lucide-react, qrcode.react, date-fns

### `lib/db` (`@workspace/db`)

Database layer using Drizzle ORM with PostgreSQL. Tables: users, movies, theatres, screens, shows, seats, bookings, reviews.

Run seed: `pnpm --filter @workspace/scripts run seed`

### `lib/api-spec` (`@workspace/api-spec`)

OpenAPI 3.1 spec. Run codegen: `pnpm --filter @workspace/api-spec run codegen`
