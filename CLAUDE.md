# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Overview

This is a mono-repo containing two projects:

| Directory | Role | Stack |
|---|---|---|
| `magamart/` | E-commerce frontend (storefront + admin panel) | Next.js 15, React 19, MUI v5, RTK Query |
| `magamart-be/` | REST backend for Magamart | NestJS 11, MongoDB/Mongoose, JWT |

`magamart/` has its own `CLAUDE.md` with detailed frontend patterns.

---

## magamart — Frontend

**Dev server:** `cd magamart && npm run dev` → http://localhost:3000  
**Build:** `npm run build` | **Lint:** `npm run lint`

### Architecture

Next.js App Router with four route groups:
- `(auth)` — `/login`, `/signup` (GuestGuard)
- `(store)` — `/`, `/products`, `/cart`, `/checkout`, `/orders` (public storefront)
- `(app)` — `/dashboard` (AuthGuard, sidebar layout)
- `(admin)` — `/admin/**` (AuthGuard + role check)

All route paths and API endpoint strings live in `paths.ts` — never hardcode them.

### State & API

RTK Query via `injectEndpoints` on `services/base-api.ts`. The base query auto-attaches `Authorization: Bearer` from the Redux store and dispatches `authActions.logout()` on 401. Only the `auth` slice is persisted via redux-persist.

### Image URLs

Backend stores relative paths. Always wrap with `getImageUrl()` from `@shared/utils` — never construct URLs manually.

### Forms & Tables

- Forms: always `<FormProvider>` + `RHFTextField`/`RhfSelect`/etc. + Yup schema
- Tables: `<CustomTable>` with `columns`, `data`, `totalCount`, `pageSize`, `page`, `onPageChange`

### Path aliases

`@root/*`, `@store/*`, `@services/*`, `@components/*`, `@slices/*`, `@shared/utils`, `@/*`

---

## magamart-be — Backend

**Dev server:** `cd magamart-be && npm run start:dev` → http://localhost:8000  
**Build:** `npm run build` | **Prod:** `npm run start:prod`  
**Tests:** `npm run test` | **Single test file:** `npx jest <path>`  
**Swagger UI:** http://localhost:8000/api (HTTP Basic auth via `SWAGGER_USER`/`SWAGGER_PASSWORD`)

### Architecture

Standard NestJS monolith. All responses wrapped by `TransformInterceptor` into `{ success, message, data }`. Paginated responses add `total`, `page`, `limit`, `totalPages` at top level.

Modules in `src/modules/`: `auth`, `users`, `products`, `categories`, `cart`, `upload`, `health`  
Shared: `src/common/guards/` (JwtAuthGuard), `src/common/interceptors/` (TransformInterceptor), `src/config/`

### Required .env

```
PORT=8000
MONGODB_URI=mongodb://localhost:27017/magamart
JWT_ACCESS_SECRET=...   JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_SECRET=...  JWT_REFRESH_EXPIRES_IN=7d
CORS_ORIGINS=http://localhost:3000
SWAGGER_USER=admin      SWAGGER_PASSWORD=admin
```
