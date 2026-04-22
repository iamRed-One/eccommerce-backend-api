# E-Commerce Backend API — Implementation Plan

Date: 2026-04-22  
Source spec: docs/superpowers/specs/2026-04-22-ecommerce-api-design.md

## 1) Delivery Strategy

We will ship in vertical slices so the API is runnable early and grows safely:

- Slice A: Project bootstrap + infrastructure + auth baseline
- Slice B: Catalog + vendor product management + approval gating
- Slice C: Cart + transactional order placement + payments snapshot
- Slice D: Events/listeners/jobs + notifications + inventory alerts
- Slice E: Admin panel + hardened authorization + test coverage + docs

Definition of done for each slice:

- Migrations and models complete
- Service-layer business logic implemented
- Form requests + policies + middleware enforced
- API resources and consistent error responses
- Feature tests passing in Dockerized PostgreSQL test DB

## 2) Phase-by-Phase Plan

## Phase 0: Foundation (Day 1)

Goals:

- Create Laravel 11 project structure in repo root
- Install and configure JWT auth package
- Add Docker stack (app/nginx/postgres/redis/mailpit)
- Add API versioning skeleton and health endpoint

Tasks:

1. Initialize Laravel 11 app in repository root.
2. Add `docker-compose.yml`, Dockerfiles, and nginx site config.
3. Configure `.env.example` for PostgreSQL, Redis, queue, cache, Mailpit SMTP.
4. Install `php-open-source-saver/jwt-auth`, publish config, generate secret.
5. Add route groups under `/api/v1/` and basic auth middleware aliasing.
6. Add global API response helper conventions.

Acceptance checks:

- `docker compose up -d` boots all services.
- `GET /api/v1/health` returns 200.
- App can run migrations against PostgreSQL.

## Phase 1: Domain Model + Migrations (Day 1-2)

Goals:

- Implement full schema from spec with FK and unique constraints.
- Add enums and Eloquent relationships.

Tasks:

1. Create enums: `UserRole`, `OrderStatus`, `ProductStatus`, `PaymentStatus`.
2. Build migrations for all tables in spec.
3. Add indexes for common filters (`products.status`, `products.category_id`, `orders.status`, etc.).
4. Implement models + relationships + casts.
5. Seed baseline categories and an admin user.

Acceptance checks:

- `php artisan migrate:fresh --seed` succeeds.
- Relationship smoke tests pass.

## Phase 2: Auth + RBAC (Day 2)

Goals:

- JWT auth and role guards fully operational.

Tasks:

1. Build auth endpoints: register/login/refresh/logout/me.
2. Create `auth.jwt` middleware and role middleware (`role:vendor`, `role:admin`).
3. Validate `is_active` users only for authenticated flows.
4. Add rate limiting profiles:
   - Public: 60 rpm
   - Authenticated: 120 rpm

Acceptance checks:

- Auth feature tests pass.
- Role middleware blocks unauthorized access correctly.

## Phase 3: Catalog + Vendor Panel (Day 3-4)

Goals:

- Public catalog and vendor CRUD complete with policy checks.

Tasks:

1. Public endpoints: categories tree, product listing/detail, storefront by vendor slug.
2. Vendor profile CRUD (`VendorProfilePolicy`).
3. Vendor products CRUD + inventory update (`ProductPolicy`).
4. Approval gate in public catalog query:
   - `vendor_profiles.is_approved = true`
   - `products.status = active`

Acceptance checks:

- Product filters and sorting work.
- Vendors can only modify own resources.

## Phase 4: Cart + Orders Transaction Flow (Day 4-5)

Goals:

- Cart lifecycle and transactional checkout complete.

Tasks:

1. Cart endpoints: add/update/remove/clear/view totals.
2. `OrderService::placeOrderFromCart()` with DB transaction.
3. Use row-level locking (`SELECT ... FOR UPDATE`) for inventory rows.
4. Create order, order_items, payment mock record, status history, and clear cart.
5. Dispatch `OrderPlaced` event after commit.

Acceptance checks:

- Out-of-stock and insufficient-stock paths return 422.
- Concurrent checkout tests prevent oversell.

## Phase 5: Events, Jobs, Notifications (Day 5)

Goals:

- Queue-driven notifications and low-stock alerts.

Tasks:

1. Events: `OrderPlaced`, `OrderStatusUpdated`.
2. Listeners:
   - `NotifyCustomerOrderPlaced`
   - `NotifyVendorsOrderPlaced`
   - `CheckInventoryLevels`
   - `NotifyCustomerStatusUpdated`
3. Jobs implementing `ShouldQueue` on Redis default queue.
4. Mailables for customer/vendor notifications via Mailpit.

Acceptance checks:

- Queue worker processes jobs.
- Mailpit receives expected messages.

## Phase 6: Admin Panel + Hardening (Day 6)

Goals:

- Complete admin workflows and secure data access.

Tasks:

1. User listing/status toggle.
2. Vendor approval/rejection endpoint.
3. Admin product and order listing/filtering.
4. Admin order status update with event dispatch.
5. Low-stock report endpoint.

Acceptance checks:

- Admin tests cover all critical actions.
- Non-admin roles denied with 403.

## Phase 7: Test Matrix + Quality Gates (Day 6-7)

Goals:

- Comprehensive feature testing aligned to spec.

Tasks:

1. Implement test classes:
   - `AuthTest`
   - `ProductTest`
   - `CartTest`
   - `OrderTest`
   - `VendorTest`
   - `AdminTest`
2. Add factories for all entities.
3. Add CI command set (lint/test) for repeatability.

Acceptance checks:

- Full suite green on PostgreSQL test DB.
- Minimum happy-path + critical-failure-path coverage for each module.

## 3) Build Order (What to code first)

1. Boot Laravel + Docker
2. Migrations + models + enums
3. JWT auth + middleware + rate limits
4. Public catalog
5. Vendor panel
6. Cart + orders transaction
7. Events/jobs/emails
8. Admin endpoints
9. Test expansion + polish

## 4) Project Conventions

- Keep controllers thin: delegate to services.
- Keep validation in Form Requests only.
- Use policies for ownership checks; avoid inline authorization in controllers.
- Use API Resources for response shaping.
- Return consistent JSON errors (`message`, `errors`, `code`).
- Dispatch side effects after transaction commit where correctness depends on committed state.

## 5) Immediate Start Checklist (Today)

- [ ] Initialize Laravel 11 project in repo root
- [ ] Add Docker compose stack and configs
- [ ] Configure PostgreSQL/Redis/Mailpit environment
- [ ] Install and wire JWT auth package
- [ ] Add `/api/v1/health` endpoint
- [ ] Create first migrations (`users` update with role/is_active, `vendor_profiles`, `categories`, `products`, `inventory`)
- [ ] Verify `docker compose up` + `php artisan migrate`

## 6) Risks and Mitigations

- Inventory race conditions:
  - Mitigation: lock rows with `FOR UPDATE`, add concurrency tests.
- Authorization drift:
  - Mitigation: centralize policies and role middleware, add forbidden-path tests.
- Queue/mail misconfiguration in Docker:
  - Mitigation: explicit env defaults + startup verification checklist.
- Scope creep:
  - Mitigation: freeze v1 API contract and defer non-spec extras.

## 7) Progress Tracking

Use this status model while implementing:

- Not started
- In progress
- Blocked
- Done

Track per module: Infrastructure, Auth, Catalog, Cart, Orders, Vendor, Admin, Events/Jobs, Testing.
