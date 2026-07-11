# Diagrams

Architecture and flow diagrams for NearBuy. See [`../ARCHITECTURE.md`](../ARCHITECTURE.md) for the full write-up.

## Suggested diagrams

| File | Diagram |
|------|---------|
| `system-architecture.png` | 3-tier overview (PWA → REST API → MongoDB / Twilio / Razorpay) |
| `multi-tenancy-model.png` | Platform → Township → Store → Products/Orders hierarchy |
| `order-payment-flow.png` | Order creation → Razorpay checkout → verify → webhook |
| `store-onboarding-flow.png` | Owner apply → Admin review → Store live |
| `data-model.png` | Collections & relationships (ERD) |
| `deployment-topology.png` | Ingress → RESTAPI (stateless) + SPA + MongoDB |

## Editable source diagrams (Mermaid)

You can render these directly on GitHub.

### System Architecture
```mermaid
flowchart TD
    C[Clients: Customer / Store / Staff / Admin<br/>React 19 PWA]
    C -->|HTTPS REST /api · JWT| API[REST API Backend]
    API --> DB[(MongoDB<br/>multi-tenant)]
    API --> T[Twilio Verify<br/>SMS OTP]
    API --> R[Razorpay<br/>Payments + Webhooks]
```

### Multi-Tenancy Hierarchy
```mermaid
flowchart TD
    P[Platform — Super Admin] --> TW[Township]
    TW --> B[Building / Block]
    TW --> S[Store — Tenant]
    S --> CAT[Categories]
    S --> PR[Products]
    S --> ST[Staff]
    S --> OR[Orders]
```

### Order + Payment Flow
```mermaid
sequenceDiagram
    participant Cust as Customer
    participant API as RESTAPI
    participant RZP as Razorpay
    Cust->>API: POST /orders (validate min, compute fees)
    Cust->>API: POST /payments/razorpay/create-order
    API->>RZP: create order
    Cust->>RZP: Checkout (UPI/Card)
    Cust->>API: POST /payments/razorpay/verify
    API->>RZP: verify signature
    RZP-->>API: POST /webhook/razorpay (async truth)
    API-->>Cust: order paid
```

### Store Onboarding Flow
```mermaid
flowchart LR
    O[Owner applies] --> Q[Pending queue]
    Q --> A{Admin review}
    A -->|Approve| L[Store created + live]
    A -->|Reject| X[Rejected + reason]
```
