# Magamart

Full-stack e-commerce platform. Mono-repo containing the Next.js storefront/admin frontend and the NestJS REST backend.

---

## Projects

| Directory | Role | Stack |
|---|---|---|
| [`magamart/`](./magamart/) | Storefront + admin panel | Next.js 15, React 19, MUI v5, RTK Query |
| [`magamart-be/`](./magamart-be/) | REST API | NestJS 11, MongoDB, JWT |

---

## Quick Start

### Backend

```bash
cd magamart-be
npm install
cp .env.example .env   # fill in MONGODB_URI and JWT secrets
npm run start:dev
```

Server → http://localhost:8000  
Swagger → http://localhost:8000/api

### Frontend

```bash
cd magamart
npm install
npm run dev
```

App → http://localhost:3000

> The frontend expects the backend running at `http://localhost:8000`. Set `NEXT_PUBLIC_API_URL` in `magamart/.env.local` if your backend runs elsewhere.

---

## Seed Data

Run these in order against a fresh database:

```bash
cd magamart-be
npm run db:seed-admin       # creates admin account
npm run db:seed-categories  # seeds product categories
npm run db:seed-products    # seeds ~60 products with real images
```

**Seeded credentials**

| Role | Email | Password |
|---|---|---|
| Admin | `admin@magamart.com` | `Admin@123` |

---

## Environment Variables

### magamart-be

```env
PORT=8000
MONGODB_URI=mongodb://localhost:27017/magamart
JWT_ACCESS_SECRET=your-access-secret
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_SECRET=your-refresh-secret
JWT_REFRESH_EXPIRES_IN=7d
CORS_ORIGINS=http://localhost:3000
SWAGGER_USER=admin
SWAGGER_PASSWORD=admin
# optional — order confirmation email
ACS_CONNECTION_STRING=
ACS_SENDER_ADDRESS=DoNotReply@yourdomain.com
```

### magamart (optional)

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

---

## Features

- **Storefront** — product listing with search, filter by category, price range sort; product detail with recommendations; cart; checkout
- **Auth** — JWT access + refresh tokens, bcrypt password hashing, hashed refresh token stored in DB
- **Orders** — stock validation, price snapshot at checkout, stock decrement, cart clear; full lifecycle `pending → processing → shipped → delivered`
- **Admin panel** — product CRUD with image upload, category management, order status management, analytics dashboard (revenue by month, orders by status, top products)
- **Recommendations** — same-category suggestions (up to 6), newest first

---

## API Overview

| Resource | Public endpoints | Auth endpoints |
|---|---|---|
| Auth | POST `/auth/signup`, `/auth/login`, `/auth/refresh` | POST `/auth/logout` |
| Products | GET `/products`, `/products/:id`, `/products/:id/recommendations` | POST/PUT/DELETE `/products` |
| Categories | GET `/categories` | POST/PUT/DELETE `/categories` |
| Cart | — | GET/POST/PUT/DELETE `/cart` |
| Orders | — | POST `/orders`, GET `/orders/my`, GET `/orders/:id` |
| Analytics | — | GET `/analytics/dashboard` (admin) |

Full endpoint reference: [`magamart-be/README.md`](./magamart-be/README.md)

---

## Testing

```bash
cd magamart-be
npm run test        # unit tests
npm run test:cov    # with coverage
```

Covered modules: `orders.service`, `auth.service`, `cart.service`

---

## Development Notes

See [`NOTES.md`](./NOTES.md) for a detailed write-up of the agent-assisted workflow, bugs caught during development, design decisions, and lessons learned.
