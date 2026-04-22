# E-Commerce Backend API — Design Spec
**Date:** 2026-04-22
**Stack:** Laravel 11, PostgreSQL 16, Redis, Docker, JWT Auth, Mailpit, PHPUnit

---

## 1. Goals

A production-grade multi-vendor marketplace REST API built for a developer portfolio/resume. Demonstrates JWT auth, RBAC, queue-driven notifications, inventory management, order processing, and API versioning — all running in Docker with PostgreSQL.

---

## 2. Architecture

**Pattern:** Controller → Service → Model (thin controllers, business logic in service classes)

**All routes prefixed:** `/api/v1/`

**Rate limiting:**
- Public endpoints: 60 requests/minute
- Authenticated endpoints: 120 requests/minute

### Folder Structure
```
app/
  Http/
    Controllers/Api/V1/     ← all API controllers
    Middleware/              ← role middleware (role:vendor, role:admin)
    Requests/               ← form request validation classes
  Services/                 ← AuthService, ProductService, OrderService, CartService, etc.
  Enums/                    ← UserRole, OrderStatus, ProductStatus, PaymentStatus
  Events/                   ← OrderPlaced, OrderStatusUpdated
  Listeners/                ← job-dispatching listeners
  Jobs/                     ← SendOrderConfirmationEmail, SendVendorNewOrderEmail, etc.
  Policies/                 ← ProductPolicy, OrderPolicy, VendorProfilePolicy
  Models/                   ← Eloquent models
```

---

## 3. Infrastructure (Docker Compose)

| Service   | Image              | Purpose                          | Port |
|-----------|--------------------|----------------------------------|------|
| `app`     | php:8.3-fpm        | Laravel application (FPM)        | —    |
| `nginx`   | nginx:alpine       | Web server / reverse proxy       | 8080 |
| `postgres`| postgres:16        | Primary database                 | 5432 |
| `redis`   | redis:alpine       | Queue driver + cache             | 6379 |
| `mailpit` | axllent/mailpit    | Local SMTP mail catcher          | 8025 (UI), 1025 (SMTP) |

Laravel queue connection: `redis`
Laravel cache driver: `redis`
Laravel mail driver: `smtp` → pointing at Mailpit

---

## 4. Database Schema

### `users`
| Column     | Type    | Notes                                 |
|------------|---------|---------------------------------------|
| id         | bigint  | PK                                    |
| name       | string  |                                       |
| email      | string  | unique                                |
| password   | string  | bcrypt hashed                         |
| role       | enum    | customer \| vendor \| admin           |
| is_active  | boolean | default true; admin can deactivate    |

### `vendor_profiles`
| Column       | Type    | Notes                        |
|--------------|---------|------------------------------|
| id           | bigint  | PK                           |
| user_id      | bigint  | FK → users                   |
| store_name   | string  |                              |
| store_slug   | string  | unique                       |
| description  | text    |                              |
| is_approved  | boolean | default false                |

### `categories`
| Column    | Type   | Notes                              |
|-----------|--------|------------------------------------|
| id        | bigint | PK                                 |
| name      | string |                                    |
| slug      | string | unique                             |
| parent_id | bigint | nullable FK → categories (self)    |

### `products`
| Column      | Type    | Notes                                    |
|-------------|---------|------------------------------------------|
| id          | bigint  | PK                                       |
| vendor_id   | bigint  | FK → users (vendor role)                 |
| category_id | bigint  | FK → categories                          |
| name        | string  |                                          |
| slug        | string  | unique                                   |
| description | text    |                                          |
| price       | decimal | 10,2                                     |
| status      | enum    | draft \| active \| inactive              |

### `product_images`
| Column     | Type    | Notes            |
|------------|---------|------------------|
| id         | bigint  | PK               |
| product_id | bigint  | FK → products    |
| url        | string  |                  |
| is_primary | boolean | default false    |

### `inventory`
| Column               | Type    | Notes                           |
|----------------------|---------|---------------------------------|
| id                   | bigint  | PK                              |
| product_id           | bigint  | FK → products (unique)          |
| quantity             | integer | current stock                   |
| low_stock_threshold  | integer | default 5                       |

### `carts`
| Column  | Type   | Notes              |
|---------|--------|--------------------|
| id      | bigint | PK                 |
| user_id | bigint | FK → users (unique)|

### `cart_items`
| Column     | Type    | Notes            |
|------------|---------|------------------|
| id         | bigint  | PK               |
| cart_id    | bigint  | FK → carts       |
| product_id | bigint  | FK → products    |
| quantity   | integer |                  |

### `orders`
| Column       | Type    | Notes                                           |
|--------------|---------|-------------------------------------------------|
| id           | bigint  | PK                                              |
| user_id      | bigint  | FK → users (customer)                           |
| status       | enum    | pending \| confirmed \| processing \| shipped \| delivered \| cancelled |
| total_amount | decimal | 10,2                                            |
| notes        | text    | nullable                                        |

### `order_items`
| Column     | Type    | Notes                       |
|------------|---------|-----------------------------|
| id         | bigint  | PK                          |
| order_id   | bigint  | FK → orders                 |
| product_id | bigint  | FK → products               |
| vendor_id  | bigint  | FK → users (snapshot)       |
| quantity   | integer |                             |
| unit_price | decimal | 10,2 (price at time of order)|

### `order_status_histories`
| Column     | Type    | Notes                         |
|------------|---------|-------------------------------|
| id         | bigint  | PK                            |
| order_id   | bigint  | FK → orders                   |
| status     | enum    | same as orders.status         |
| changed_by | bigint  | FK → users                    |
| notes      | text    | nullable                      |
| created_at | timestamp |                             |

### `payments`
| Column          | Type    | Notes                          |
|-----------------|---------|--------------------------------|
| id              | bigint  | PK                             |
| order_id        | bigint  | FK → orders (unique)           |
| method          | string  | mock                           |
| status          | enum    | pending \| completed \| failed |
| amount          | decimal | 10,2                           |
| transaction_ref | string  | generated UUID                 |

---

## 5. API Endpoints

### Auth — `/api/v1/auth`
```
POST   /register          public    register as customer or vendor
POST   /login             public    returns JWT access + refresh token
POST   /refresh           public    swap refresh token for new access token
POST   /logout            auth      invalidate current token
GET    /me                auth      current user profile
```

### Catalog — Public
```
GET    /api/v1/categories              list all categories (nested)
GET    /api/v1/products                list active products (filter: category, vendor, price_min, price_max, search, sort)
GET    /api/v1/products/{slug}         single product detail + inventory status
GET    /api/v1/vendors/{slug}          vendor storefront + their active products
```

### Cart — customer only
```
GET    /api/v1/cart                    view cart with item totals
POST   /api/v1/cart/items              add item {product_id, quantity}
PATCH  /api/v1/cart/items/{id}         update quantity
DELETE /api/v1/cart/items/{id}         remove item
DELETE /api/v1/cart                    clear entire cart
```

### Orders — customer only
```
POST   /api/v1/orders                  place order from current cart
GET    /api/v1/orders                  customer's order history (paginated)
GET    /api/v1/orders/{id}             order detail + status history
```

### Vendor Panel — vendor role required (approval only gates public catalog visibility)
```
GET    /api/v1/vendor/profile          get store profile
PUT    /api/v1/vendor/profile          update store profile
GET    /api/v1/vendor/products         vendor's own products (paginated)
POST   /api/v1/vendor/products         create product
PUT    /api/v1/vendor/products/{id}    update product
DELETE /api/v1/vendor/products/{id}    delete product
PUT    /api/v1/vendor/products/{id}/inventory   update stock quantity
GET    /api/v1/vendor/orders           orders containing vendor's items
PATCH  /api/v1/vendor/orders/{orderId}/items/{itemId}/status   update item fulfillment status
```

### Admin Panel — admin only
```
GET    /api/v1/admin/users                         list all users (paginated, filterable)
PATCH  /api/v1/admin/users/{id}/status             activate / deactivate user
GET    /api/v1/admin/vendors                       list all vendor applications
PATCH  /api/v1/admin/vendors/{id}/approve          approve or reject vendor
GET    /api/v1/admin/products                      all products regardless of status
GET    /api/v1/admin/orders                        all orders (paginated, filterable by status)
PATCH  /api/v1/admin/orders/{id}/status            update order status (fires event)
GET    /api/v1/admin/inventory/low-stock           products at or below low_stock_threshold
```

---

## 6. Order Placement Flow

`POST /api/v1/orders` executes inside a **single database transaction**:

1. Assert cart is not empty
2. Lock and validate inventory for every cart item (`SELECT FOR UPDATE`)
3. Fail fast with 422 if any item is out of stock or insufficient quantity
4. Decrement `inventory.quantity` for each item
5. Create `orders` record (status: `pending`)
6. Create `order_items` records (snapshot vendor_id + unit_price)
7. Create `payments` record (method: mock, status: completed, transaction_ref: UUID)
8. Create initial `order_status_histories` entry
9. Clear `cart_items`
10. Commit transaction
11. Fire `OrderPlaced` event (outside transaction)

---

## 7. Events, Listeners & Jobs

### Events
| Event                | Fired when                              |
|---------------------|-----------------------------------------|
| `OrderPlaced`        | Order successfully created              |
| `OrderStatusUpdated` | Admin changes order status              |

### Listeners → Jobs (all queued via Redis)

`OrderPlaced` fires three listeners:
| Listener                       | Job dispatched                                      |
|-------------------------------|-----------------------------------------------------|
| `NotifyCustomerOrderPlaced`    | `SendOrderConfirmationEmail`                        |
| `NotifyVendorsOrderPlaced`     | `SendVendorNewOrderEmail` (one per vendor in order) |
| `CheckInventoryLevels`         | `CheckLowStockAlert` (for each item below threshold)|

`OrderStatusUpdated` fires one listener:
| Listener                       | Job dispatched               |
|-------------------------------|------------------------------|
| `NotifyCustomerStatusUpdated`  | `SendOrderStatusUpdateEmail` |

All jobs implement `ShouldQueue`, dispatched to the `default` Redis queue.

---

## 8. RBAC & Authorization

**Role middleware** (registered in `bootstrap/app.php`):
- `auth.jwt` — validates JWT, injects authenticated user
- `role:vendor` — asserts `user->role === UserRole::Vendor`
- `role:admin` — asserts `user->role === UserRole::Admin`

**Policies:**
| Policy               | Guards                                              |
|---------------------|-----------------------------------------------------|
| `ProductPolicy`      | Vendor can only update/delete their own products    |
| `OrderPolicy`        | Customer can only view their own orders             |
| `VendorProfilePolicy`| Vendor can only update their own profile            |

Vendor products only appear in the public catalog when `vendor_profiles.is_approved = true` AND `products.status = active`. Unapproved vendors can still access their own vendor panel to set up their store and create products — approval only gates public visibility, not panel access.

---

## 9. Testing Strategy

**Framework:** PHPUnit (bundled with Laravel)
**Database:** Separate `ecommerce_test` PostgreSQL database in Docker
**Trait:** `RefreshDatabase` on all test classes
**Factories:** Model factories for all entities

| Test Class      | Key scenarios covered                                    |
|----------------|----------------------------------------------------------|
| `AuthTest`      | register, login, refresh, logout, /me, duplicate email   |
| `ProductTest`   | list, filter by category/vendor, search, single product  |
| `CartTest`      | add, update quantity, remove, clear, out-of-stock guard  |
| `OrderTest`     | place order, inventory decrement, payment record, status history |
| `VendorTest`    | profile CRUD, product CRUD, cannot edit others' products |
| `AdminTest`     | vendor approval, order status change, user deactivation  |

---

## 10. Key Technical Decisions

| Decision | Choice | Reason |
|---|---|---|
| Auth library | `php-open-source-saver/jwt-auth` | Maintained fork of tymon/jwt-auth, Laravel 11 compatible |
| Queue driver | Redis | Faster than database queue, demonstrates real queue setup |
| Payment | Mock (UUID transaction_ref) | Focus on architecture; Stripe can be dropped in later |
| Mail catcher | Mailpit (Docker) | No external accounts; identical SMTP interface to Mailtrap |
| Versioning | `/api/v1/` prefix only | Single version, structured for easy future expansion |
| Inventory locking | `SELECT FOR UPDATE` | Prevents race conditions on concurrent order placement |
