# NearBuy — System Architecture

This document describes the architecture, multi-tenancy model, data schema, and key request flows of the NearBuy hyperlocal grocery delivery platform.

---

## 1. Architectural Overview

NearBuy is a **3-tier, API-first, multi-tenant SaaS** application.

```
+--------------------------------------------------------------+
¦                        CLIENTS (PWA)                           ¦
¦   Customer App ¦ Store Owner ¦ Staff Portal ¦ Admin Console    ¦
¦              React 19 SPA + Tailwind + Shadcn/UI               ¦
+--------------------------------------------------------------+
                            ¦  HTTPS · REST · JWT (/api prefix)
                            ?
+--------------------------------------------------------------+
¦                     APPLICATION TIER                           ¦
¦                    FastAPI (Python, async)                     ¦
¦                                                                ¦
¦  Auth & RBAC ¦ Stores ¦ Products ¦ Orders ¦ Payments ¦ Admin   ¦
¦  OTP Service ¦ Fee/Commission Engine ¦ Excel Bulk Ops ¦ Hooks  ¦
+---------------------------------------------------------------+
        ¦                   ¦                      ¦
        ?                   ?                      ?
+--------------+   +----------------+    +------------------+
¦   Twilio     ¦   ¦    MongoDB     ¦    ¦    Razorpay      ¦
¦  Verify API  ¦   ¦  (Motor async) ¦    ¦  Payments + Hooks¦
¦  (SMS OTP)   ¦   ¦  multi-tenant  ¦    ¦                  ¦
+--------------+   +----------------+    +------------------+
```

### Design Principles
- **API-first:** All clients consume the same REST API under `/api`.
- **Stateless backend:** JWT bearer tokens; no server session state ? horizontally scalable.
- **Multi-tenant by scoping:** Every domain entity is scoped to a `township_id` and/or `store_id`.
- **Role-based access control:** Four roles (`customer`, `store_owner`, `staff`, `super_admin`) gate every route.
- **Async I/O:** FastAPI + Motor for non-blocking DB and external API calls.

---

## 2. Multi-Tenancy Model

NearBuy uses a **shared-database, shared-schema** multi-tenancy strategy with logical isolation. Tenancy hierarchy:

```
Platform (Super Admin)
   +-- Township  (e.g. "Prestige Lakeside Habitat")
         +-- Building / Block  (delivery scoping for residents)
         +-- Store  (independent tenant: catalog, staff, orders)
               +-- Categories
               +-- Products
               +-- Staff
               +-- Orders
```

- A **Store** is the primary tenant boundary. Store owners can only read/write data belonging to their own `store_id`.
- **Customers** are scoped to a township + building for store discovery and delivery.
- **Super Admin** has cross-tenant visibility for onboarding and analytics.

---

## 3. Authentication & Authorization

| Actor | Method | Token |
|-------|--------|-------|
| Customer | Phone ? OTP (Twilio Verify) | JWT |
| Store Owner | Email/Password or OTP | JWT |
| Staff | Email/Password | JWT |
| Super Admin | Email/Password | JWT |

- Passwords hashed with **bcrypt** (via passlib).
- JWTs signed with a server secret (`JWT_SECRET`), carrying `role` and identity claims.
- A dependency guard validates the bearer token and enforces role per endpoint.

**OTP flow:** `send-otp` ? Twilio Verify issues an SMS code ? `verify-otp` confirms with Twilio and issues a JWT, creating the user record on first login.

---

## 4. Data Model

Key MongoDB collections (documents simplified for showcase):

### `townships`
```json
{ "id": "uuid", "name": "Prestige Lakeside", "buildings": ["A", "B", "C"], "city": "Bengaluru", "is_active": true }
```

### `stores`
```json
{
  "id": "uuid", "name": "Fresh Mart", "township_id": "uuid",
  "owner_name": "…", "phone": "…", "address": "…",
  "is_active": true, "is_approved": true, "is_open": true,
  "opening_time": "08:00", "closing_time": "22:00",
  "delivery_fee": 0, "min_order": 50, "rating": 4.5
}
```

### `store_owners`
```json
{ "id": "uuid", "email": "owner@store.com", "password_hash": "…", "store_id": "uuid", "name": "…" }
```

### `super_admins`
```json
{ "id": "uuid", "email": "admin@township.com", "password_hash": "…" }
```

### `categories`
```json
{ "id": "uuid", "store_id": "uuid", "name": "Beverages", "icon": "…" }
```

### `products`
```json
{
  "id": "uuid", "store_id": "uuid", "category_id": "uuid",
  "name": "Amul Milk 500ml", "brand": "Amul", "barcode": "…",
  "mrp": 30, "selling_price": 28, "stock": 120, "unit": "500ml",
  "image_url": "…", "is_emergency": false, "is_active": true
}
```

### `users` (customers)
```json
{ "id": "uuid", "phone": "+91…", "role": "customer", "name": "…",
  "township_id": "uuid", "building": "A", "favorites": ["product_id"] }
```

### `orders`
```json
{
  "id": "uuid", "customer_id": "uuid", "store_id": "uuid",
  "items": [{ "product_id": "uuid", "name": "…", "qty": 2, "price": 28 }],
  "subtotal": 486, "platform_fee": 5, "commission_amount": 9.72,
  "total_amount": 491, "store_earnings": 471.28,
  "status": "placed | accepted | packed | out_for_delivery | delivered | cancelled",
  "payment_status": "pending | paid | refunded",
  "payment_method": "razorpay | cod",
  "razorpay_order_id": "…", "razorpay_payment_id": "…",
  "assigned_staff_id": "uuid", "created_at": "iso", "cancelled_reason": "…"
}
```

### `payment_transactions`
```json
{ "id": "uuid", "order_id": "uuid", "razorpay_order_id": "…",
  "razorpay_payment_id": "…", "amount": 491, "status": "…", "created_at": "iso" }
```

### `store_owner_registrations`
```json
{ "id": "uuid", "store_name": "…", "owner_name": "…", "email": "…", "phone": "…",
  "township_id": "uuid", "status": "pending | approved | rejected", "created_at": "iso" }
```

---

## 5. Fee & Commission Engine

On order creation the backend deterministically computes:

```
subtotal          = S (item.price × item.qty)
platform_fee      = 5                      # fixed ?
commission_amount = subtotal × 0.02        # 2%
total_amount      = subtotal + platform_fee
store_earnings    = subtotal - platform_fee - commission_amount
```

Orders below the **?50 minimum** are rejected before payment. This keeps unit economics consistent and auditable across tenants.

---

## 6. Key Request Flows

### 6.1 Customer OTP Login
```
Client ? POST /api/auth/send-otp {phone}
Backend ? Twilio Verify: start verification (SMS)
Client ? POST /api/auth/verify-otp {phone, code}
Backend ? Twilio Verify: check code ? issue JWT (+ create user if new)
```

### 6.2 Store Onboarding (Approval Workflow)
```
Owner ? POST /api/auth/store/apply           (registration submitted, status=pending)
Admin ? GET  /api/admin/registrations        (reviews queue)
Admin ? POST /api/admin/registrations/{id}/review  (approve ? creates Store + StoreOwner)
Owner ? POST /api/auth/store/login           (now active)
```

### 6.3 Order + Payment (Razorpay)
```
Customer ? POST /api/orders                          (validates min-order, computes fees)
Customer ? POST /api/payments/razorpay/create-order  (Razorpay order id)
Client   ? Razorpay Checkout (UPI/Card/NetBanking)
Customer ? POST /api/payments/razorpay/verify        (signature verified ? order paid)
Razorpay ? POST /api/webhook/razorpay                (async confirmation of truth)
```

### 6.4 Order Fulfillment
```
Store  ? PUT /api/orders/{id}/status   (accepted ? packed ? out_for_delivery ? delivered)
Store  ? PUT /api/orders/{id}/assign   (assign staff)
Staff  ? GET /api/staff/orders         (delivery queue)
```

### 6.5 Cancellation & Refund
```
Customer/Store ? POST /api/orders/{id}/cancel {reason}
Backend        ? mark cancelled, restore stock, trigger Razorpay refund if paid
```

### 6.6 Bulk Product Upload
```
Store ? GET  /api/stores/{id}/products/template          (download Excel template)
Store ? POST /api/stores/{id}/products/bulk-upload        (pandas/openpyxl parse ? validate ? insert)
```

---

## 7. Deployment Topology

```
                 +----------------------+
   Internet ---? ¦  Ingress / Reverse   ¦
                 ¦      Proxy (TLS)      ¦
                 +----------------------+
             /api/*         ¦        /* (SPA)
        +--------------------------------------+
        ?                                       ?
  FastAPI (uvicorn)                     React static build (PWA)
        ¦
        ?
   MongoDB replica
```

- Frontend and backend are decoupled; the SPA calls the backend via a configured base URL.
- The backend is stateless ? scales horizontally behind the proxy.
- All secrets (JWT, Twilio, Razorpay, DB URI) are injected via environment variables.

---

## 8. Scalability & Future Hardening
- **WebSockets** for live order tracking (replacing polling).
- **Push notifications** for order lifecycle events.
- **Router/service decomposition** of the API layer for maintainability.
- **Tiered commissions** and automated **store payouts**.
- **Read replicas / sharding** on MongoDB as GMV grows per township.
