---
name: retail-order-management
description: Domain knowledge for retail order management covering online and in-store channels - order lifecycle, inventory, payments, fulfillment, returns, and Kafka events. Use when writing requirements, specs, designs, stories or tests for any order-management feature.
---

# Retail order management (online + store)

Use this for domain language, state rules and edge cases. For the technical stack see `spring-boot-backend` and `react-frontend`. Do not use it for non-order work such as catalog authoring or marketing.

## Glossary

- **Order**: a customer's purchase. Has lines, totals, a channel and a status.
- **Order line**: one SKU, quantity, unit price, tax and discount snapshot.
- **Channel**: `WEB`, `MOBILE`, or `STORE` (assisted or POS). Channel never changes after creation.
- **Fulfillment method**: `SHIP_TO_HOME`, `CLICK_AND_COLLECT` (BOPIS), `SHIP_FROM_STORE`, or `IN_STORE_TAKE_NOW`.
- **Reservation**: stock held for an order, with an expiry. Not the same as a decrement.
- **Shipment / pickup**: one physical handover. An order may have many.
- **RMA**: a return authorization. Refunds are issued against an RMA or a cancellation, never freely.

## Modules (modular monolith)

Each module owns its data and exposes a public API plus events. No module reads another's tables.

| Module | Owns |
|---|---|
| catalog | products, SKUs, base prices |
| pricing | price lists, promotions, tax calculation |
| cart | carts, checkout sessions |
| inventory | on-hand, reservations, store and warehouse stock |
| order | orders, lines, status, audit trail |
| payment | authorizations, captures, refunds (PSP adapter) |
| fulfillment | allocation, pick/pack, shipments, pickups |
| returns | RMAs, inspection, refund triggers |
| customer | profiles, addresses (identity itself comes from the external IdP) |
| notification | email, SMS, push, driven by events |

## Order state machine

```
CREATED -> PAYMENT_PENDING -> PAID -> ALLOCATED -> PICKING -> PACKED
        -> SHIPPED | READY_FOR_PICKUP -> DELIVERED | COLLECTED -> COMPLETED
Any pre-SHIPPED state -> CANCELLED
DELIVERED | COLLECTED -> RETURN_REQUESTED -> RETURNED -> REFUNDED
```

Rules:
- Only listed transitions are legal. Anything else returns a conflict error and changes nothing.
- Every transition is recorded: who (user or system), when, from, to, reason.
- Status is derived from line and shipment state when an order is split. Define the roll-up rule in the spec.
- Store (POS) orders may jump from `CREATED` to `PAID` to `COMPLETED` in one request for take-now items. State this explicitly in the spec.

## Business rules to settle in every spec

1. **Inventory**: reserve at checkout start or at payment? Reservation expiry, behavior on expiry, and a hard rule that stock never goes below zero.
2. **Pricing**: price is snapshotted on the order line. Later price changes never alter an existing order. State rounding rule and currency.
3. **Promotions**: stacking order, exclusions, and what is refunded when a promoted line is returned.
4. **Tax**: calculated per line, rounded per line or per order (pick one), and kept by jurisdiction (store location for store orders).
5. **Payment**: authorize then capture, or capture immediately? Behavior on failure, timeout and duplicate callback.
6. **Cancellation**: allowed until which state, who may cancel, whether partial cancel is allowed.
7. **Returns**: window, condition, return-anywhere (online order returned in store and the reverse), refund method, restocking rule.
8. **Split orders**: partial shipment, backorder, ship-from-store fallback, and how the customer is told.

## Events (Kafka)

Domain events are facts in the past tense: `OrderPlaced`, `OrderPaid`, `StockReserved`, `StockReservationExpired`, `OrderAllocated`, `ShipmentDispatched`, `OrderCancelled`, `ReturnRequested`, `RefundIssued`.

Every event carries: `eventId` (UUID), `eventType`, `occurredAt`, `orderId`, `channel`, `schemaVersion`, and the minimum payload. No PII beyond ids.

Spec requirements for events:
- Which module publishes it and on which state change.
- Ordering guarantee: key by `orderId` so one order's events stay ordered.
- Consumers must be idempotent (dedupe on `eventId`).
- A schema change is backward compatible or gets a new version.
- Failure path: retry, then dead-letter topic, with an owner who monitors it.

## Edge cases that must have an acceptance criterion

- Customer double-clicks Place Order. Only one order is created (idempotency key).
- Payment succeeds but the order write fails, and the reverse.
- Last unit of stock wanted by an online customer and a store associate at the same moment.
- Reservation expires while the customer is paying.
- Price or promotion changes between cart and checkout.
- Partial refund, and refund for an item bought with a discount.
- Store loses connectivity while ringing up an order (decide: unsupported or queued, and say which).
- Event delivered twice or out of order.
- Customer cancels while the warehouse is already picking.

## Roles and access (from the external IdP)

State the permission per action, not per screen. Typical roles: `customer`, `store-associate` (limited to their own `storeId` claim), `store-manager`, `csr`, `warehouse`, `admin`. A customer can only read their own orders.

## Good vs bad requirements

- Bad: "Orders should be cancellable."
- Good: "R12 (MUST): A customer MAY cancel an order in status CREATED, PAID or ALLOCATED. Cancellation releases reservations and triggers a full refund."
- Bad AC: "Cancel works correctly."
- Good AC: "AC12 (R12): Given an order in PICKING, when the customer requests cancellation, then the request is rejected with 409 and the order status is unchanged."

## Checklist before handoff

- Every status transition has a trigger, an actor and an event.
- Each business rule above is answered or listed as an open question with an owner.
- Money is a decimal plus currency code. Never a float.
- Every event has a publisher, a key, consumers and a failure path.
- Online, store and each fulfillment method are covered, or explicitly out of scope.
- Audit trail and permissions are stated.
