# Inventory and E-Commerce: System Architecture and Data Flow

## Scope and implementation status

This document provides an architecture proposal for adding Inventory and
E-Commerce capabilities to Unity Bridge Platform. The repository currently
contains a React/Vite frontend, Firebase authentication, an Axios client pointed
at `http://localhost:5050`, and a contribution flow that starts payments through
`POST /payment/initiate` and redirects to the returned payment URL. It does not
contain a dedicated inventory, product catalog, cart, order, or backend
implementation.

Accordingly, the diagram distinguishes existing integrations from proposed
services. The API, database, inventory/order workflows, and payment callbacks
shown below are target design elements, not claims about existing backend
behavior. The existing donation flow is a reference integration; product
checkout should use the payment provider's verified server-side callback before
confirming an order.

## System architecture

```mermaid
flowchart LR
    subgraph Actors["Platform users"]
        Customer["Customer / Donor"]
        Manager["Inventory Manager / Admin"]
        Fulfillment["Fulfillment Operator"]
    end

    subgraph Frontend["Unity Bridge Platform frontend (existing React / Vite app)"]
        UI["Customer and admin UI"]
        Auth["Firebase Authentication"]
        ClientState["Redux Toolkit / React Query"]
    end

    subgraph Backend["Application backend (API boundary; implementation not in this repository)"]
        API["REST API"]
        Catalog["Product Catalog"]
        Inventory["Inventory Service"]
        CartOrder["Cart and Order Service"]
        Payment["Payment Orchestration"]
        FulfillmentSvc["Fulfillment and Returns"]
    end

    subgraph Data["Backend persistence (technology to be selected)"]
        ProductDB[("Products and prices")]
        StockDB[("Stock balances and movement ledger")]
        OrderDB[("Carts, orders, and order items")]
    end

    Firebase["Firebase Auth"]
    Gateway["Payment gateway (SSLCommerz is referenced by current donation UI)"]
    Notify["Email / notification service (optional)"]

    Customer --> UI
    Manager --> UI
    Fulfillment --> UI
    UI <--> ClientState
    UI --> Auth
    Auth <--> Firebase
    UI -->|"HTTPS API requests + Firebase identity token (recommended)"| API

    API --> Catalog
    API --> Inventory
    API --> CartOrder
    API --> Payment
    API --> FulfillmentSvc

    Catalog <--> ProductDB
    Inventory <--> StockDB
    CartOrder <--> OrderDB
    CartOrder -->|"check / reserve / release stock"| Inventory
    CartOrder -->|"create payment session"| Payment
    Payment <--> Gateway
    Gateway -->|"signed server-to-server result (proposed)"| Payment
    Payment -->|"verified payment status"| CartOrder
    FulfillmentSvc -->|"dispatch / cancel / return updates"| CartOrder
    FulfillmentSvc -->|"restock approved returns"| Inventory
    CartOrder -.-> Notify
    Inventory -.-> Notify
```

The current frontend API client uses a local development URL, and the private
Axios client is commented out. Production API hosting, token verification,
authorization, database technology, and notification delivery must therefore
be confirmed when the backend is designed. The recommended API boundary should
authenticate requests and enforce role-based permissions server-side; frontend
route guards alone are not authorization.

## Data-flow diagram

```mermaid
sequenceDiagram
    autonumber
    actor Buyer as Customer
    actor Admin as Inventory Manager
    participant UI as React Frontend
    participant Auth as Firebase Auth
    participant API as Backend API
    participant Catalog as Product Catalog
    participant Inventory as Inventory Service
    participant Orders as Cart / Order Service
    participant Payment as Payment Service
    participant Gateway as Payment Gateway
    participant DB as Backend Data Store
    actor Ops as Fulfillment Operator

    Admin->>UI: Create/update product and price
    UI->>API: Submit product changes
    API->>Catalog: Validate manager permissions and product data
    Catalog->>DB: Save product
    DB-->>Catalog: Product saved
    Catalog-->>UI: Updated product

    Admin->>UI: Record stock receipt or adjustment
    UI->>API: Submit quantity change and reason
    API->>Inventory: Validate permission and adjustment
    Inventory->>DB: Append stock movement and update balance
    DB-->>Inventory: Updated available quantity
    Inventory-->>UI: Stock updated

    Buyer->>UI: Browse products and add items to cart
    UI->>API: Request catalog and availability
    API->>Catalog: Read active products and prices
    Catalog->>DB: Load product data
    DB-->>Catalog: Product data
    API->>Inventory: Read available quantities
    Inventory->>DB: Load stock balances
    DB-->>Inventory: Available quantities
    API-->>UI: Product, price, and availability
    UI->>Auth: Check signed-in user
    Auth-->>UI: Firebase user identity
    Buyer->>UI: Submit checkout and delivery details
    UI->>API: Create checkout request
    API->>Orders: Validate cart, price, and customer
    Orders->>Catalog: Re-check authoritative prices
    Catalog->>DB: Read current prices
    DB-->>Catalog: Current prices
    Orders->>Inventory: Atomically reserve requested stock
    Inventory->>DB: Reserve stock if all lines are available
    alt Stock unavailable
        DB-->>Inventory: Reservation rejected
        Inventory-->>Orders: Insufficient stock
        Orders-->>UI: Return unavailable items; do not charge
    else Stock reserved
        DB-->>Inventory: Reservation created with expiry
        Inventory-->>Orders: Reservation ID and expiry
        Orders->>DB: Save pending order and item/price snapshots
        Orders->>Payment: Request payment session for order total
        Payment->>Gateway: Create hosted checkout session
        Gateway-->>Payment: Checkout URL and provider reference
        Payment-->>Orders: Payment session details
        Orders-->>UI: Order reference and checkout URL
        UI->>Gateway: Redirect buyer to hosted checkout
        Buyer->>Gateway: Complete or abandon payment
        Gateway->>Payment: Send signed payment result (server-to-server)
        Payment->>Payment: Verify signature, amount, currency, and status
        Payment->>Orders: Report verified result (idempotently)
        alt Payment verified successful
            Orders->>Inventory: Confirm reservation and deduct stock
            Inventory->>DB: Commit stock movement and new balance
            Orders->>DB: Mark order paid and ready for fulfillment
            Orders-->>UI: Show order confirmation
            Ops->>API: Retrieve paid orders for fulfillment
            API->>Orders: Load fulfillment queue
            Orders->>DB: Read paid orders
            Ops->>API: Submit dispatch / delivery status
            API->>Orders: Update fulfillment status
            Orders->>DB: Save status and tracking reference
        else Payment failed, cancelled, or expired
            Orders->>Inventory: Release reservation
            Inventory->>DB: Restore available-to-sell quantity
            Orders->>DB: Mark order failed / cancelled / expired
            Orders-->>UI: Show payment outcome and retry option
        end
    end
```

### Data and consistency rules

- The backend is authoritative for product prices, stock availability, order
  totals, permissions, and payment status. Never trust values supplied only by
  the browser.
- Reserve stock atomically before opening payment checkout, using a defined
  expiry. Failed, cancelled, and expired checkouts release the reservation.
- Confirm payment from a verified provider callback or server-side status
  check, not from the buyer's browser redirect. Make callback processing
  idempotent so retries cannot create duplicate charges, orders, or deductions.
- Store order-item snapshots (product name/SKU, unit price, quantity, and
  applicable tax/shipping) so later catalog changes do not rewrite order
  history.
- Maintain an append-only stock movement history for receipts, adjustments,
  reservations, sales, cancellations, and approved returns. Restock a return
  only after inspection/approval.
- Protect administrative stock and catalog operations with server-side roles
  and record who made each change.
