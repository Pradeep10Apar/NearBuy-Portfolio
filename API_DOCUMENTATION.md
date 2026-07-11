# NearBuy — API Documentation

Complete REST API reference for the NearBuy platform.

- **Base URL:** `https://<host>/api`
- **Format:** JSON
- **Auth:** `Authorization: Bearer <JWT>` (except public/auth endpoints)
- **Roles:** `customer`, `store_owner`, `staff`, `super_admin`

> This is a showcase reference. Request/response bodies are simplified.

---

## Conventions

| Item | Value |
|------|-------|
| Content-Type | `application/json` |
| Auth header | `Authorization: Bearer <token>` |
| IDs | UUID strings |
| Timestamps | ISO 8601 (UTC) |
| Currency | INR (?) |

**Common status codes:** `200` OK · `201` Created · `400` Bad Request · `401` Unauthorized · `403` Forbidden · `404` Not Found · `422` Validation Error.

---

## 1. Authentication

### Send OTP
`POST /auth/send-otp` · *public*
```json
{ "phone": "+919000000000" }
```
Triggers a Twilio Verify SMS.

### Verify OTP
`POST /auth/verify-otp` · *public*
```json
{ "phone": "+919000000000", "code": "123456" }
```
? `{ "token": "<jwt>", "user": { ... } }`

### Admin Login
`POST /auth/admin/login` · *public*
```json
{ "email": "admin@township.com", "password": "••••••" }
```

### Store Owner Login
`POST /auth/store/login` · *public*
```json
{ "email": "owner@store.com", "password": "••••••" }
```

### Store Owner Register (direct)
`POST /auth/store/register` · *public*

### Store Owner Apply (approval workflow)
`POST /auth/store/apply` · *public* — submits a registration for admin review.

### Application Status
`GET /auth/store/application-status/{phone}` · *public*

### Staff Login
`POST /auth/staff/login` · *public*

---

## 2. Townships

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/townships` | any | List townships |
| POST | `/townships` | super_admin | Create township |
| GET | `/townships/{township_id}` | any | Township detail |
| PUT | `/townships/{township_id}` | super_admin | Update township |

---

## 3. Stores

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/stores` | any | List active/approved stores (by township) |
| GET | `/stores/all` | super_admin | List all stores (any status) |
| POST | `/stores` | super_admin | Create store |
| GET | `/stores/{store_id}` | any | Store detail |
| PUT | `/stores/{store_id}` | store_owner/admin | Update store |
| PUT | `/stores/{store_id}/hours` | store_owner | Set opening/closing hours |
| POST | `/stores/{store_id}/toggle-open` | store_owner | Manually open/close store |
| PUT | `/stores/{store_id}/approve` | super_admin | Approve store |
| GET | `/stores/{store_id}/analytics` | store_owner | Store sales analytics |

**Store hours body:**
```json
{ "opening_time": "08:00", "closing_time": "22:00" }
```

---

## 4. Categories

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/stores/{store_id}/categories` | any | List categories |
| POST | `/stores/{store_id}/categories` | store_owner | Create category |
| PUT | `/stores/{store_id}/categories/{category_id}` | store_owner | Update category |
| DELETE | `/stores/{store_id}/categories/{category_id}` | store_owner | Delete category |

---

## 5. Products

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/stores/{store_id}/products` | any | List active products |
| GET | `/stores/{store_id}/products/all` | store_owner | All products (incl. inactive) |
| GET | `/stores/{store_id}/products/emergency` | any | Emergency essentials |
| POST | `/stores/{store_id}/products` | store_owner | Create product |
| GET | `/products/{product_id}` | any | Product detail |
| PUT | `/stores/{store_id}/products/{product_id}` | store_owner | Update product |
| DELETE | `/stores/{store_id}/products/{product_id}` | store_owner | Delete product |

### Bulk Operations (Excel)
| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/stores/{store_id}/products/template` | store_owner | Download Excel template |
| POST | `/stores/{store_id}/products/bulk-upload` | store_owner | Upload `.xlsx` (multipart) ? bulk insert |
| DELETE | `/stores/{store_id}/products/bulk-delete` | store_owner | Bulk delete products |

**Product body:**
```json
{
  "name": "Amul Milk 500ml", "brand": "Amul", "barcode": "890...",
  "category_id": "uuid", "mrp": 30, "selling_price": 28,
  "stock": 120, "unit": "500ml", "image_url": "https://...",
  "is_emergency": false
}
```

---

## 6. Orders

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/orders` | customer | Create order (validates ?50 min, computes fees) |
| GET | `/orders` | customer/store_owner | List orders (scoped by role) |
| GET | `/orders/{order_id}` | any (scoped) | Order detail |
| PUT | `/orders/{order_id}/status` | store_owner/staff | Update lifecycle status |
| POST | `/orders/{order_id}/cancel` | customer/store_owner | Cancel + refund if paid |
| PUT | `/orders/{order_id}/assign` | store_owner | Assign staff to order |
| GET | `/staff/orders` | staff | Staff delivery queue |

**Create order body:**
```json
{
  "store_id": "uuid",
  "items": [{ "product_id": "uuid", "qty": 2 }],
  "payment_method": "razorpay",
  "building": "A", "notes": "Leave at door"
}
```

**Status update body:**
```json
{ "status": "packed" }
```
Valid statuses: `placed ? accepted ? packed ? out_for_delivery ? delivered`, plus `cancelled`.

**Cancel body:**
```json
{ "reason": "Out of stock" }
```

---

## 7. Payments (Razorpay)

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| POST | `/payments/razorpay/create-order` | customer | Create a Razorpay order |
| POST | `/payments/razorpay/verify` | customer | Verify payment signature |
| GET | `/payments/razorpay/status/{order_id}` | customer | Payment status |
| POST | `/webhook/razorpay` | Razorpay | Async payment webhook |

**Create Razorpay order:**
```json
{ "order_id": "uuid", "amount": 491 }
```
? `{ "razorpay_order_id": "order_...", "amount": 49100, "currency": "INR", "key_id": "rzp_..." }`

**Verify:**
```json
{
  "razorpay_order_id": "order_...",
  "razorpay_payment_id": "pay_...",
  "razorpay_signature": "..."
}
```

---

## 8. Profile & Favorites

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/profile` | any | Current user profile |
| PUT | `/profile` | any | Update profile |
| GET | `/profile/favorites` | customer | List favorites |
| POST | `/profile/favorites/{product_id}` | customer | Add favorite |
| DELETE | `/profile/favorites/{product_id}` | customer | Remove favorite |

---

## 9. Staff Management

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/stores/{store_id}/staff` | store_owner | List staff |
| POST | `/stores/{store_id}/staff` | store_owner | Add staff |
| DELETE | `/stores/{store_id}/staff/{staff_id}` | store_owner | Remove staff |

---

## 10. Admin

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/admin/analytics` | super_admin | Platform-wide analytics |
| GET | `/admin/registrations` | super_admin | Store registration queue |
| GET | `/admin/registrations/{registration_id}` | super_admin | Registration detail |
| POST | `/admin/registrations/{registration_id}/review` | super_admin | Approve / reject store |

**Review body:**
```json
{ "action": "approve", "notes": "Verified documents" }
```

---

## 11. Misc

| Method | Endpoint | Role | Description |
|--------|----------|------|-------------|
| GET | `/search` | any | Product/store search |
| POST | `/seed` | — | Seed demo data (dev only) |
| GET | `/` | — | Health check |

---

## Error Format
```json
{ "detail": "Order value below minimum of ?50" }
```

## Authentication Recap
1. Obtain a JWT via the relevant login/verify endpoint.
2. Send it on every protected call: `Authorization: Bearer <token>`.
3. The backend enforces role permissions per endpoint; mismatches return `403`.
