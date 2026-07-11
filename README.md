# NearBuy — Hyperlocal Grocery Delivery SaaS
NearBuy Repo is a private repo since it's in Production. This Repo has all the portfolio details about that Repo. Such as Architecture, Scope, Tech Stack, Busine Model and Revenue Model etc.

> A production-ready, multi-tenant SaaS platform for **hyperlocal grocery delivery inside residential townships** — think "Blinkit for your gated community." One platform serves many townships, each with multiple independent grocery stores, staff, and residents.

> **Note:** This is a **portfolio / showcase repository**. It contains documentation, architecture, and screenshots only. The application source code is private.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-02042B?logo=razorpay&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?logo=twilio&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white)

---

## Table of Contents
- [Overview](#overview)
- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Key Features](#key-features)
- [User Roles](#user-roles)
- [Business & Revenue Model](#business--revenue-model)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Third-Party Integrations](#third-party-integrations)
- [Screenshots](#screenshots)
- [Documentation](#documentation)
- [Status & Roadmap](#status--roadmap)

---

## Overview

NearBuy is a **multi-tenant** e-commerce platform purpose-built for the hyperlocal, ultra-fast delivery model within closed residential communities (townships / gated societies). Instead of a single centralized warehouse, NearBuy connects residents directly to the **grocery stores already operating inside or near their township**, enabling 10–30 minute delivery with zero last-mile complexity.

The platform is delivered as **Software-as-a-Service**: a Super Admin operates the platform, onboards townships, and approves stores. Each store owner runs their own storefront, catalog, staff, and orders — fully isolated from other tenants.

## The Problem

- Residents in large townships want instant grocery delivery but national quick-commerce apps have poor coverage, high minimums, and no local store relationships.
- Local grocery stores have inventory and proximity but **no digital storefront, no order management, and no delivery workflow.**
- There is no platform that maps the *closed-community* structure (township → building → resident) onto an ordering and fulfillment system.

## The Solution

NearBuy digitizes the existing local grocery ecosystem:

1. **Super Admin** onboards a township and approves local stores.
2. **Store Owners** self-register, get approved, upload their catalog (individually or in bulk via Excel), and go live.
3. **Residents** verify via phone OTP, pick their township & building, browse nearby stores, and order.
4. **Store Staff** receive orders and fulfill deliveries within the township.
5. The platform earns a small **platform fee + commission** on every transaction.

---

## Key Features

### Customer (Resident)
- 📱 **OTP phone login** (real SMS via Twilio)
- 🏙️ Township & building selection (multi-tenant scoping)
- 🛒 Store browsing, category filters, product search
- ⚡ Emergency essentials quick-order section
- ❤️ Favorites / wishlist
- 💳 **Live payments via Razorpay** (UPI, Cards, Net Banking) + Cash on Delivery
- 📦 Real-time order tracking & order history

### Store Owner
- 📊 Sales dashboard (today's orders, revenue, pending, low-stock alerts)
- 📦 Full product CRUD + inventory tracking
- 📁 **Bulk product upload via Excel** (with downloadable template)
- 🗂️ Category management
- 🕒 **Store open/close hours & manual open toggle**
- 🧾 Order management (accept → pack → deliver), with **order cancellation & refunds**
- 👥 Staff management
- 💰 Earnings breakdown (net of platform fee & commission)

### Store Staff
- 🚴 Assigned-order queue & delivery status updates

### Super Admin
- 🏢 Township management
- ✅ **Store onboarding approval workflow**
- 📈 Platform-wide revenue & order analytics
- 🏪 Store directory with status controls

### Platform
- 📲 **PWA** (Add to Home Screen) + QR code sharing page
- 🔐 JWT role-based access control (customer / store_owner / staff / super_admin)
- 🧮 Automatic platform fee & commission computation
- 🪝 Razorpay payment webhooks

---

## User Roles

| Role | Auth Method | Responsibilities |
|------|-------------|------------------|
| **Super Admin** | Email + Password | Manage townships, approve stores, view platform analytics |
| **Store Owner** | Email/Password or OTP | Manage catalog, orders, staff, store hours |
| **Store Staff** | Email + Password | Fulfill & deliver assigned orders |
| **Customer** | Phone OTP | Browse, order, track, pay |

---

## Business & Revenue Model

NearBuy monetizes each transaction with transparent, auto-deducted fees.

- **Platform Fee:** ₹5 fixed per order
- **Commission:** 2% of order subtotal
- **Minimum Order Value:** ₹50

**Store Earnings = Subtotal − Platform Fee (₹5) − Commission (2%)**

**Example — ₹500 order:**
| Line item | Amount |
|-----------|--------|
| Customer pays | ₹500 |
| Platform fee | ₹5 |
| Commission (2%) | ₹10 |
| **Store owner earns** | **₹485** |
| **Platform revenue** | **₹15** |

This scales linearly with GMV across all stores and townships on the platform.

---

## Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **React 19** | UI Framework |
| **React Router 7** | Client-side Routing |
| **Tailwind CSS** | Styling |
| **Shadcn/UI** | Component Library (Radix primitives) |
| **Axios** | HTTP Client |
| **Lucide Icons** | Icon Library |
| **Sonner** | Toast Notifications |
| **PWA** | Progressive Web App (manifest, icons, offline-ready) |

### Backend
| Technology | Purpose |
|------------|---------|
| **Python 3** | Language |
| **FastAPI** | API Framework |
| **MongoDB** | Database |
| **Motor** | Async MongoDB Driver |
| **PyJWT** | JWT Authentication |
| **bcrypt/passlib** | Password Hashing |
| **Pandas + openpyxl** | Excel Bulk Operations |
| **pytz** | Timezone Handling |

### Integrations
| Service | Purpose |
|---------|---------|
| **Twilio Verify** | SMS OTP Authentication |
| **Razorpay** | Payment Gateway (UPI, Cards, Net Banking) |

---

## System Architecture

NearBuy follows a classic **3-tier, API-driven, multi-tenant** architecture. Tenancy is enforced at the data layer by scoping every store, product, and order to a `township_id` / `store_id`.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                    │
│                                                                              │
│    👤 Residents      🏪 Store Owners      🚴 Staff      👨‍💼 Super Admin      │
│         │                  │                 │               │               │
│         └──────────────────┼─────────────────┼───────────────┘               │
│                            ▼                                                 │
│                  ┌─────────────────────┐                                     │
│                  │   React 19 PWA      │                                     │
│                  │   (Single Page App) │                                     │
│                  │                     │                                     │
│                  │ • Tailwind + Shadcn │                                     │
│                  │ • Role-based Views  │                                     │
│                  │ • Offline Support   │                                     │
│                  └──────────┬──────────┘                                     │
└─────────────────────────────┼───────────────────────────────────────────────┘
                              │ HTTPS / REST (/api)
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              API LAYER                                       │
│                                                                              │
│                  ┌─────────────────────┐                                     │
│                  │   FastAPI Backend   │                                     │
│                  │                     │                                     │
│                  │ • JWT Auth (4 roles)│                                     │
│                  │ • Multi-tenant APIs │                                     │
│                  │ • Fee Calculation   │                                     │
│                  │ • Webhook Handlers  │                                     │
│                  └──────────┬──────────┘                                     │
└─────────────────────────────┼───────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│     Twilio      │ │    MongoDB      │ │    Razorpay     │
│   (SMS OTP)     │ │ (Multi-tenant)  │ │   (Payments)    │
│                 │ │                 │ │                 │
│ • Phone verify  │ │ • Townships     │ │ • UPI           │
│ • Rate limiting │ │ • Stores        │ │ • Cards         │
│                 │ │ • Products      │ │ • Net Banking   │
│                 │ │ • Orders        │ │ • Webhooks      │
│                 │ │ • Users         │ │ • Refunds       │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

### Multi-Tenancy Model

```
Platform (NearBuy)
    │
    ├── Township A (Prestige Lakeside)
    │       ├── Store 1 (Krishna Groceries)
    │       │       ├── Products
    │       │       ├── Orders
    │       │       └── Staff
    │       └── Store 2 (Fresh Mart)
    │               ├── Products
    │               ├── Orders
    │               └── Staff
    │
    └── Township B (Brigade Gateway)
            └── Store 3 (Quick Stop)
                    ├── Products
                    ├── Orders
                    └── Staff
```

See **[ARCHITECTURE.md](./ARCHITECTURE.md)** for detailed data models and request flows.

---

## Third-Party Integrations

| Service | Purpose | Implementation |
|---------|---------|----------------|
| **Twilio Verify** | Real SMS OTP for customer login | Verify API with rate limiting |
| **Razorpay** | UPI / Card / Net Banking payments | Orders API + Webhook verification |
| **MongoDB Atlas** | Multi-tenant cloud database | Motor async driver |

---

## Screenshots

App screenshots are available in [`/screenshots`](./screenshots):

| Screen | Description |
|--------|-------------|
| Customer Home | Township selection, store listing |
| Product Browse | Category filters, search, cart |
| Checkout | Razorpay payment integration |
| Store Dashboard | Sales metrics, order queue |
| Product Management | CRUD, bulk upload |
| Admin Panel | Township & store management |
| PWA Install | Add to home screen experience |

---

## Documentation

| Document | Description |
|----------|-------------|
| **[ARCHITECTURE.md](./ARCHITECTURE.md)** | System design, multi-tenancy model, data schema, request flows |
| **[API_DOCUMENTATION.md](./API_DOCUMENTATION.md)** | Complete REST API reference (50+ endpoints) |
| **[diagrams/](./diagrams)** | Architecture & flow diagrams |

---

## Status & Roadmap

### ✅ Live / Complete
- Multi-role dashboards (Customer, Store Owner, Staff, Admin)
- OTP authentication via Twilio
- Razorpay payment integration (UPI, Cards, Net Banking)
- Store self-registration + admin approval workflow
- Bulk Excel product upload with template
- Dynamic platform fees & commission calculation
- Minimum order validation (₹50)
- Store hours management (open/close times)
- Order cancellation & refunds
- PWA + QR code sharing
- Legal pages (Terms, Privacy, Refund Policy)

### 🚧 Roadmap
- Real-time order tracking via WebSockets (currently polling)
- Push notifications (FCM)
- Tiered commission structures
- Automated store payouts
- Restaurant vertical (prep time, add-ons, customizations)
- Ratings & reviews system
- Promotions & discount codes
- Analytics dashboard enhancements

---

## Contact

**Pradeep Aparanji**
- GitHub: [@Pradeep10Apar](https://github.com/Pradeep10Apar)

---

<p align="center">
  <i>Built as a scalable, multi-tenant hyperlocal commerce platform.<br/>
  Source code is private; this repository showcases the design and architecture.</i>
</p>

<p align="center">
  <b>Interested in a demo? Contact me!</b>
</p>
