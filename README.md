# CareerOS-test# Service Boundaries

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
