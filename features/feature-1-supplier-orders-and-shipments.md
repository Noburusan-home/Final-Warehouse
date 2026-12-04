# Feature: Supplier Orders and Outbound Shipments

**Feature ID:** 1
**Branch pattern:** `feature/1-supplier-orders-and-shipments`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Workers record supplier orders and outbound shipments, and can correct or cancel them before they are completed.
**Depends on:** None
**Related:** [ADR-0010](../docs/adr/0010-warehouse-timezone.md), [ADR-0011](../docs/adr/0011-optimistic-concurrency.md), [ADR-0014](../docs/adr/0014-no-public-warehouse-access.md), [Orders screen](../docs/Ui/feature-1-orders/dashboard-orders-shipments.jpg)

---

## User Stories

### US-1.1: Create a supplier order
**As a** Worker
**I want to** create a supplier order with supplier, customer number, order date, P.O. number, and product lines
**So that** the warehouse has a record of what it ordered

**Priority:** P1
**Independent test:** Create supplier order `PO-1001` and read the same fields back
**Acceptance scenarios:** see ### US-1.1 under Gherkin AC

### US-1.2: Edit an open supplier order
**As a** Worker
**I want to** change an open supplier order
**So that** a mistake can be fixed before the order is completed

**Priority:** P1
**Independent test:** Change the customer number on an open order and see `version` increase
**Acceptance scenarios:** see ### US-1.2 under Gherkin AC

### US-1.3: Cancel a supplier order
**As a** Worker
**I want to** cancel an open supplier order once, safely if the request is repeated
**So that** a stopped order is not ordered twice and inventory is not changed twice

**Priority:** P1
**Independent test:** Cancel `PO-1001` twice and see one cancelled order
**Acceptance scenarios:** see ### US-1.3 under Gherkin AC

### US-1.4: Create and deliver an outbound shipment
**As a** Worker
**I want to** record an outbound shipment and later mark it delivered
**So that** the warehouse knows what left and when it was received

**Priority:** P1
**Independent test:** Create outbound shipment `SH-1`, then complete it with a delivery date
**Acceptance scenarios:** see ### US-1.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A Worker MUST be able to create a supplier order with supplier name, supplier address, customer number, order date, and P.O. number.
- **FR-002**: P.O. number MUST be unique. A duplicate returns `400` `{ "message": "P.O. number is already in use." }`.
- **FR-003**: Order date and ship date MUST be warehouse calendar dates in `America/Chicago`. A date stored as `2026-03-08` MUST still be `2026-03-08` after the daylight saving transition.
- **FR-004**: A product line MUST include SKU, description, quantity, price, and total. Quantity MUST be an integer greater than zero.
- **FR-005**: A Worker MUST be able to edit an open supplier order or open outbound shipment by sending the current `version`.
- **FR-006**: A stale `version` MUST return `409` `{ "message": "This record was updated by someone else. Reload and try again." }` and MUST NOT write.
- **FR-007**: A Worker MUST be able to cancel an open supplier order or open outbound shipment.
- **FR-008**: A second cancel MUST return `200` with `{ "message": "Already cancelled." }` and MUST NOT write a second audit action `cancel`.
- **FR-009**: A completed outbound shipment (status `delivered`) MUST reject edits and cancel with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-010**: Completing an outbound shipment MUST require a delivery date and `received_by`.
- **FR-011**: Lists MUST be paged. `pageSize` greater than 100 MUST return `400` `{ "message": "pageSize must be between 1 and 100." }`.
- **FR-012**: Unsigned requests MUST return `401`. There is no public order list.

---

## Assumptions

- The caller is a signed-in Worker or Manager. Sign-in UI is out of scope.
- Supplier orders and outbound shipments are shared warehouse documents.
- Completing delivery does not change inventory balances. Inventory is Features 5 and 8.
- "Today" is the calendar date in `America/Chicago`.

---

## Edge Cases

- Missing required field → `400` and no row.
- Duplicate P.O. number → `400` and the first order is unchanged.
- Order date `2026-03-08` saved before or after the spring daylight saving change → the stored date remains `2026-03-08`.
- Two Workers edit the same open order → the second `version` gets `409`.
- Cancel an open order → `cancelled`. Cancel it again → `200` `Already cancelled.` and still one cancel audit row.
- Edit or cancel a delivered outbound shipment → `400` `Completed records cannot be changed.`
- Quantity `0` → `400` `{ "message": "Quantity must be greater than zero." }`.
- Unsigned list → `401`.
- Unknown id → `404`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated test before merge.
- **SC-002**: Create, edit, cancel, and deliver responses match the JSON in API Requirements.
- **SC-003**: A repeated cancel does not create a second cancel audit row.
- **SC-004**: A delivered outbound shipment cannot be edited.
- **SC-005**: The calendar date `2026-03-08` is unchanged across the daylight saving transition.

---

## Key Entities

- **Supplier order**: Open, completed, or cancelled order to a supplier. Has product lines.
- **Outbound shipment**: Open or delivered shipment leaving the warehouse. Has product lines.
- **Product line**: SKU, description, quantity, price, and total on one document.
- **Worker**: The signed-in person stored as the audit actor.

---

## Initial Data Model

### `supplier_orders`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `supplier_name` | VARCHAR(200) | Required |
| `supplier_address` | VARCHAR(300) | Required |
| `customer_number` | VARCHAR(40) | Required |
| `order_date` | DATE | Required. Warehouse calendar date. |
| `po_number` | VARCHAR(40) | Required, unique |
| `status` | VARCHAR(20) | `open`, `completed`, or `cancelled` |
| `version` | INTEGER | Required. Starts at 1. |
| `createdBy` | INTEGER | Server actor |
| `createdAt` | DATETIME | UTC |
| `updatedAt` | DATETIME | UTC |

### `order_lines`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `supplierOrderId` | INTEGER FK | Required |
| `sku` | VARCHAR(40) | Required |
| `description` | VARCHAR(200) | Required |
| `quantity` | INTEGER | Required, greater than zero |
| `price` | DECIMAL(10,2) | Required, zero or greater |
| `total` | DECIMAL(10,2) | Required |

### `outbound_shipments`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `po_number` | VARCHAR(40) | Required |
| `customer_number` | VARCHAR(40) | Required |
| `shipped_from` | VARCHAR(200) | Required |
| `shipped_to` | VARCHAR(200) | Required |
| `shipped_date` | DATE | Required. Warehouse calendar date. |
| `driver_name` | VARCHAR(100) | Required |
| `delivery_date` | DATE | Required only when delivered |
| `received_by` | VARCHAR(100) | Required only when delivered |
| `status` | VARCHAR(20) | `open`, `delivered`, or `cancelled` |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |

### `shipment_lines`

Same line shape as `order_lines`, with `outboundShipmentId`.

### `audit_events`

See [ADR-0012](../docs/adr/0012-audit-history.md). This feature writes `entity` `supplier_orders` or `outbound_shipments`.

### Associations

- A supplier order has many order lines.
- An outbound shipment has many shipment lines.
- An outbound shipment MAY share a P.O. number with a supplier order.

---

## Gherkin AC

### US-1.1 — Create a supplier order

#### Scenario: Create a supplier order
*   **Given** I am a signed-in Worker
*   **When** I create a supplier order with P.O. number `PO-1001`, order date `2026-03-08`, and one product line for SKU `SKU-100` quantity `2`
*   **Then** the API returns `201` with `status` `open`, `version` `1`, and that order date
*   **And** one audit row with action `create` exists

#### Scenario: Daylight saving does not change the order date
*   **Given** supplier order `PO-1001` has order date `2026-03-08`
*   **When** the America/Chicago daylight saving transition occurs
*   **Then** reading the order still returns order date `2026-03-08`

#### Scenario: Duplicate P.O. number
*   **Given** P.O. number `PO-1001` exists
*   **When** I create another supplier order with P.O. number `PO-1001`
*   **Then** the API returns `400` with `{ "message": "P.O. number is already in use." }`

---

### US-1.2 — Edit an open supplier order

#### Scenario: Edit an open supplier order
*   **Given** supplier order `PO-1001` is `open` at `version` `1`
*   **When** I send `version` `1` and customer number `C-99`
*   **Then** the API returns `200` with customer number `C-99` and `version` `2`

#### Scenario: Stale version is rejected
*   **Given** supplier order `PO-1001` is at `version` `2`
*   **When** I edit it with `version` `1`
*   **Then** the API returns `409` with `{ "message": "This record was updated by someone else. Reload and try again." }`
*   **And** the order stays at `version` `2`

---

### US-1.3 — Cancel a supplier order

#### Scenario: Cancel an open supplier order
*   **Given** supplier order `PO-1001` is `open`
*   **When** I cancel it
*   **Then** the API returns `200` with `status` `cancelled`

#### Scenario: Duplicate cancel does not repeat the action
*   **Given** supplier order `PO-1001` is `cancelled`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`
*   **And** there is still one audit row with action `cancel` for that order

---

### US-1.4 — Create and deliver an outbound shipment

#### Scenario: Create an outbound shipment
*   **Given** I am a signed-in Worker
*   **When** I create an outbound shipment with ship date `2026-12-01`, from `Dock A`, to `North Supply`, driver `Ada`
*   **Then** the API returns `201` with `status` `open` and `version` `1`

#### Scenario: Deliver an outbound shipment
*   **Given** outbound shipment `SH-1` is `open` at `version` `1`
*   **When** I complete it with `version` `1`, delivery date `2026-12-03`, and `received_by` `Sam`
*   **Then** the API returns `200` with `status` `delivered` and `version` `2`

#### Scenario: A delivered shipment cannot be edited
*   **Given** outbound shipment `SH-1` is `delivered`
*   **When** I edit the driver
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

#### Scenario: Unsigned callers cannot list orders
*   **Given** I am not signed in
*   **When** I request the supplier order list
*   **Then** the API returns `401` with `{ "message": "Authentication is required." }`

---

## Data Ownership

Supplier orders and outbound shipments are shared by signed-in Workers and Managers. They are not public.

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` `{ "message": "Authentication is required." }` |
| **Worker read** | Every supplier order and outbound shipment |
| **Worker write** | Create, edit, and cancel while `open`. Complete delivery while `open`. |
| **Manager** | Same as Worker for this feature |
| **Completed** | `delivered` or a completed order cannot be edited |
| **Unknown id** | `404` `{ "message": "Not found." }` |
| **UI** | Screens show only API data for the signed-in caller |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/orders?page=1&pageSize=25` | Worker | Paged supplier orders |
| `POST` | `/warehouse/orders` | Worker | Create |
| `PUT` | `/warehouse/orders/:id` | Worker | Edit open order |
| `POST` | `/warehouse/orders/:id/cancel` | Worker | Cancel |
| `POST` | `/warehouse/shipments` | Worker | Create outbound shipment |
| `PUT` | `/warehouse/shipments/:id` | Worker | Edit open shipment |
| `POST` | `/warehouse/shipments/:id/cancel` | Worker | Cancel |
| `POST` | `/warehouse/shipments/:id/deliver` | Worker | Complete delivery |

**Create request:**
```json
{
  "supplier_name": "Acme Supply",
  "supplier_address": "100 Industrial Rd",
  "customer_number": "C-22",
  "order_date": "2026-03-08",
  "po_number": "PO-1001",
  "lines": [
    { "sku": "SKU-100", "description": "Widget", "quantity": 2, "price": "10.00", "total": "20.00" }
  ]
}
```

**Create response** `201`:
```json
{
  "id": 1,
  "po_number": "PO-1001",
  "order_date": "2026-03-08",
  "status": "open",
  "version": 1
}
```

**Edit request:**
```json
{ "version": 1, "customer_number": "C-99" }
```

**Edit response** `200`: the order including `"version": 2`.

**Cancel response** `200`:
```json
{ "id": 1, "status": "cancelled", "version": 2 }
```

**Duplicate cancel response** `200`:
```json
{ "id": 1, "status": "cancelled", "message": "Already cancelled." }
```

**Deliver request:**
```json
{ "version": 1, "delivery_date": "2026-12-03", "received_by": "Sam" }
```

**Deliver response** `200`:
```json
{ "id": 4, "status": "delivered", "delivery_date": "2026-12-03", "received_by": "Sam", "version": 2 }
```

**List response** `200`: `{ "items": [], "page": 1, "pageSize": 25, "total": 0 }`.

**Errors:** `{ "message": "..." }`. Stale version `409`. Completed edit `400`. Unsigned `401`. Unknown `404`.

---

## Screen Requirements

### [View: Supplier orders] — route name `orders`
*   Heading: **Supplier orders**
*   Primary action: **New supplier order**
*   Table columns: P.O. number, supplier, order date, status
*   One page of rows. Control: **Next page**
*   **Empty state:** `"No supplier orders yet."`
*   Open orders show **Edit** and **Cancel**. Delivered or cancelled orders do not show **Edit**.

### [View: Outbound shipments] — route name `shipments`
*   Heading: **Outbound shipments**
*   Primary action: **New outbound shipment**
*   Open shipments show **Edit**, **Cancel**, and **Mark delivered**
*   **Empty state:** `"No outbound shipments yet."`

![Supplier orders and outbound shipments](../docs/Ui/feature-1-orders/dashboard-orders-shipments.jpg)

![Recent supplier orders](../docs/Ui/feature-1-orders/dashboard-recent-orders.jpg)

![Open outbound shipments](../docs/Ui/feature-1-orders/dashboard-pending-shipments.jpg)

---

## Definition of Done

*   [ ] Backend and frontend implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests and `npm test` passes
*   [ ] API, data model, and behavior references updated if code exists
*   [ ] Screen headings match this file

---

## Out of Scope

*   Sign-in UI
*   Public or anonymous order lists
*   Inventory balance changes ([Feature 5](./feature-5-inventory-accuracy.md))
*   Receipts ([Feature 8](./feature-8-receiving-inspection.md))
*   Carrier booking and payment
