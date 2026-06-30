# Development Notes — Magamart

## Project Summary

Magamart is a full-stack e-commerce platform built as a solo project with significant AI assistance (Claude Code). The stack is NestJS + MongoDB for the backend and Next.js 15 App Router for the frontend.

---

## Agent Workflow

### How the work was divided

Most of the scaffolding and boilerplate was agent-generated with human review at each milestone. The workflow was roughly:

1. **Define the data model first.** I described the entities (users, products, cart, orders, categories) and the agent generated the Mongoose schemas and NestJS module structure. I reviewed each schema before moving on.

2. **Feature-by-feature, backend before frontend.** For each feature (auth, products, cart, orders), I had the agent write the backend first — service, controller, DTOs — then the frontend RTK Query slice and page component.

3. **Auth was done carefully by hand.** The JWT access+refresh token pattern, bcrypt password hashing, and refresh token hashing before storage were areas where I gave explicit requirements rather than letting the agent freestyle. The agent implemented them correctly, but I reviewed each line.

4. **Admin dashboard was largely agent-driven.** The ApexCharts integration, MongoDB aggregation pipelines for analytics, and the admin layout were all generated and then lightly edited.

---

## Where the Agent Helped Most

- **Boilerplate elimination.** Module wiring, DTO classes with class-validator decorators, Swagger annotations — all generated correctly first-try. This probably saved 4-6 hours.
- **MongoDB aggregation pipelines.** The analytics queries (revenue by month, orders by status, top products) were non-trivial. The agent wrote correct `$group` and `$lookup` stages on the first attempt.
- **RTK Query service layer.** The pattern of `injectEndpoints` on a shared `baseAPI`, with automatic token injection and logout-on-401, was proposed by the agent and worked cleanly.
- **UX details.** Loading skeletons, out-of-stock overlays, debounced search, and toast notifications were all agent additions that I kept without modification.

---

## Where the Agent Failed or Needed Correction

### Bug: getMyOrders excluded delivered orders
At one point the agent added a filter to `getMyOrders` to exclude `status: 'delivered'` orders — the stated reasoning was "cleaning up the active orders view". This was wrong. Customers need to see their full order history, including completed orders. I caught this in review and reverted it.

**Lesson:** The agent sometimes applies "reasonable-sounding" logic that subtly changes business rules. Always read service-layer diffs carefully, not just controller diffs.

### Missing: RolesGuard never wired
The agent implemented `RolesGuard` and the `@Roles()` decorator correctly but never applied them to any endpoint. The admin routes relied entirely on the frontend `AdminGuard` for access control — which only hides UI, not the API. This was a meaningful security gap.

**Lesson:** The agent implements infrastructure but doesn't always connect it. Security-critical wiring (guards, middleware, validation) needs an explicit checklist pass, not just a "looks good" review.

### Locale leak: India defaults in checkout
The project was initially scaffolded with Indian locale defaults (INR currency, "PIN Code", "India" as default country, Indian city/state placeholders). The agent was later asked to convert to USD, and it correctly updated the currency and shipping fee, but the shipping address form kept Indian placeholders for several iterations before I caught it.

**Lesson:** When doing a sweeping find-and-replace type change (locale conversion), explicitly ask the agent to audit every form field, placeholder, label, and default value — don't assume it propagates changes consistently.

### Missing: Zero test coverage
I did not ask the agent to write tests until the end of the project. The agent was capable of writing them (it knows Jest, NestJS Testing, mock patterns) but it doesn't proactively add tests unless instructed. Service logic — particularly order creation with stock validation — should have had tests from the start.

**Lesson:** Tests need to be part of the initial task prompt for each feature, not an afterthought.

### Secret committed to git
The `.env` file was added to `.gitignore` from the start, but an early `git add .` committed it before the ignore rule was in place. The agent didn't flag this. The file contained an Azure Communication Services connection string.

**Lesson:** Run `git status` before every commit and scan for `.env` files explicitly. The agent will execute `git add -A` if asked without questioning whether secrets are included.

---

## Supervision Approach

**What I reviewed personally:**
- All schema definitions before they were used as the basis for further work
- Auth module (JWT strategy, guard logic, token storage)
- Order creation service (stock check, price snapshot, stock decrement, cart clear sequence)
- All git diffs before committing

**What I delegated without review:**
- CSS/Tailwind classes and layout decisions
- Swagger annotation bodies
- Static seed data
- Email template HTML

**What I should have reviewed more carefully:**
- Service-layer query filters (the `getMyOrders` bug lived here)
- Guard wiring across all controllers (the `RolesGuard` gap lived here)
- Environment file status in git

---

## Design Decisions

### Recommendations feature interpretation
The spec asked for "product suggestions relevant to them." I interpreted this as:
- **Logged-in users with order history:** surface products from a category they've previously ordered, but different from the current product's category — this surfaces discovery across their purchase history.
- **Guests or users with no history:** fall back to same-category products (standard "related products").

A more sophisticated approach would weight by purchase frequency or recency. That was out of scope for this project's timeline, but the hook infrastructure is in place — `useGetMyOrdersQuery` is already called on the product detail page.

### No real payment processing
Payment is simulated with a `pi_test_${timestamp}` intent string. This was a deliberate scope decision — integrating Stripe would require a separate Stripe account, webhook handling, and idempotency logic that wasn't core to demonstrating the architecture.

### MongoDB over PostgreSQL
The `magamart-be` backend uses MongoDB/Mongoose rather than PostgreSQL/Drizzle. This was chosen because the product catalog and cart structures benefit from document flexibility during rapid prototyping.
