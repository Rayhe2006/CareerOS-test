# Service Boundaries

Defines the responsibilities and boundaries for the three core services: **Product Catalog**, **Order Management**, and **User Authentication**.

## Overview

Each service owns its own data and exposes a narrow, well-defined API. Services never reach into another service's database directly — all cross-service communication happens through API calls or async events.

## Product Catalog Service

**Responsibility:** product listings, categories, pricing, and search/filtering.

- `GET /products` — list/browse/search
- `GET /products/{id}` — product detail
- `POST /products`, `PUT /products/{id}` — admin write endpoints for catalog updates

Has no knowledge of orders or users beyond a referenced product ID.

## Order Management Service

**Responsibility:** cart, checkout, order state, and payment status.

- References `product_id` and `user_id` by value only — no foreign-key joins across services
- Publishes order-status events (`created`, `paid`, `shipped`, `cancelled`) for other services to consume
- Owns the payment/transaction lifecycle for an order

## User Authentication Service

**Responsibility:** identity, credentials, sessions, and roles/permissions.

- Issues JWTs/session tokens consumed by the other two services for authorization
- No other service stores password data — Auth is the single source of truth for identity

## Boundary Rule

> Services communicate only via API calls or async events — never direct database access across service lines.

This keeps each service independently deployable, testable, and scalable, and prevents schema changes in one service from silently breaking another.

## Architecture Diagram

```mermaid
flowchart LR
    Client -->|HTTPS| Gateway
    Gateway -->|GET/POST /products*| Catalog[Product Catalog Service]
    Gateway -->|GET/POST /orders*| Orders[Order Management Service]
    Gateway -->|POST /login, /session*| Auth[User Authentication Service]

    Orders -->|validate token| Auth
    Orders -->|fetch price/availability by product_id| Catalog
    Catalog -->|publish stock-changed event| Bus[(Event Bus)]
    Orders -->|publish order-status event| Bus
    Bus --> Catalog
    Bus --> Orders

    Catalog --- CatalogDB[(Catalog DB)]
    Orders --- OrdersDB[(Orders DB)]
    Auth --- AuthDB[(Auth DB)]
```

## Example Interaction: Checkout Flow

1. Client submits checkout with a cart of `product_id`s and a session token.
2. **Order Management** calls **Auth** to validate the token and resolve `user_id` (does not read Auth's database directly).
3. **Order Management** calls **Catalog** for current price and stock per `product_id`.
4. If stock is available, Order Management creates the order, charges payment, and publishes an `order.created` event.
5. **Catalog** consumes `order.created` to decrement inventory and publishes a `stock.changed` event.
6. No service ever queries another service's tables directly — every step above is an API call or an event.

## Success Metrics / SLAs

| Service | p95 response time | Expected load | Error rate target | Availability |
|---|---|---|---|---|
| Product Catalog | < 150 ms (read), < 300 ms (write) | 500 req/s peak (read-heavy, ~90% GET) | < 0.5% 5xx | 99.9% |
| Order Management | < 300 ms (checkout path) | 50 req/s peak | < 0.1% 5xx (payment-sensitive) | 99.95% |
| User Authentication | < 100 ms (token validation) | 800 req/s peak (called by every other service) | < 0.1% 5xx | 99.95% |

These are starting targets, not measured production numbers — they should be validated against real load-test results and revised once traffic data exists.

## References

- Newman, S. — *Building Microservices* (O'Reilly): [https://samnewman.io/books/building_microservices/](https://samnewman.io/books/building_microservices/)
- Fowler, M. — "Microservices": [https://martinfowler.com/articles/microservices.html](https://martinfowler.com/articles/microservices.html)
- AWS Prescriptive Guidance — "Decomposing monoliths into microservices": [https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-integrating-microservices/decomposing-monolith.html](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-integrating-microservices/decomposing-monolith.html)
- Microsoft Azure Architecture Center — "Design a microservices architecture": [https://learn.microsoft.com/en-us/azure/architecture/microservices/design/](https://learn.microsoft.com/en-us/azure/architecture/microservices/design/)
