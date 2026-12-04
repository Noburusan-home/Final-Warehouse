# Feature: Receipts

**Feature ID:** 8
**Branch pattern:** `feature/8-receiving-inspection`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Workers record a receipt against a P.O. number, inspect lines, and complete the receipt. Completed receipts cannot be edited.
**Depends on:** [Feature 1 — Supplier Orders and Outbound Shipments](./feature-1-supplier-orders-and-shipments.md)
**Related:** [Receipts screen](../docs/Ui/feature-8-receiving/dashboard-receive-stock.jpg)

---

## User Stories

### US-8.1: Create a receipt
**As a** Worker
**I want to** start a receipt for a P.O. number
**So that** arriving goods are inspected before they are available

**Priority:** P1
**Independent test:** Create receipt `R-1` for `PO-1001` with status `expected`
**Acceptance scenarios:** see ### US-8.1 under Gherkin AC

### US-8.2: Edit an open receipt
**As a** Worker
**I want to** correct the received quantity while the receipt is open
**So that** the count matches the dock

**Priority:** P1
**Independent test:** Change received quantity with the current version
**Acceptance scenarios:** see ### US-8.2 under Gherkin AC

### US-8.3: Cancel a receipt
**As a** Worker
**I want to** cancel an expected receipt, including a repeated request
**So that** a truck that did not arrive is not received twice

**Priority:** P1
**Independent test:** Cancel twice and see no available inventory change
**Acceptance scenarios:** see ### US-8.3 under Gherkin AC

### US-8.4: Complete inspection
**As a** Worker
**I want to** complete a receipt after lines are inspected
**So that** accepted units become available once

**Priority:** P1
**Independent test:** Complete `R-1`; a later edit returns `400`
**Acceptance scenarios:** see ### US-8.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A receipt MUST reference a P.O. number.
- **FR-002**: Each line MUST include SKU and received quantity greater than zero, or an exception flag.
- **FR-003**: Status MUST be `expected`, `inspecting`, `received`, `exception`, or `cancelled`.
- **FR-004**: Units MUST NOT be added to available inventory before status is `received`.
- **FR-005**: A wrong or unknown SKU MUST set status `exception` and MUST NOT add those units to available inventory.
- **FR-006**: Edit of an open receipt (`expected`, `inspecting`, or `exception`) MUST send `version`. Stale version MUST return `409`.
- **FR-007**: Cancel is allowed only from `expected`. A second cancel MUST return `200` `{ "message": "Already cancelled." }` and MUST NOT change inventory.
- **FR-008**: Complete MUST set status `received` and add only accepted quantities to available inventory once.
- **FR-009**: A `received` receipt MUST reject edits and cancel with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-010**: Received date MUST be a warehouse calendar date and MUST stay the same across the `America/Chicago` daylight saving transition.
- **FR-011**: Unsigned access MUST return `401`.

---

## Assumptions

- The supplier order may already exist. A receipt MAY be created when the P.O. number is known even if the order row is created later.
- Damage found during receiving can also be a Feature 2 damage report. This feature only flags the line.

---

## Edge Cases

- Complete with no accepted lines → `400` `{ "message": "Receipt has no accepted quantity." }`.
- Duplicate complete → `400` and available inventory does not increase again.
- Cancel from `inspecting` → `400` `{ "message": "Only an expected receipt can be cancelled." }`.
- Duplicate cancel from `cancelled` → `200` `Already cancelled.`
- Received date `2026-03-08` is unchanged by DST.
- Unknown receipt id → `404`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has an automated test before merge.
- **SC-002**: Create, edit, cancel, and complete JSON match API Requirements.
- **SC-003**: Available inventory increases once, only when the receipt is `received`.
- **SC-004**: A received receipt cannot be edited.

---

## Key Entities

- **Receipt**: Inbound document for one P.O. number.
- **Receipt line**: SKU, received quantity, and whether the line is accepted or an exception.

---

## Initial Data Model

### `receipts`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `po_number` | VARCHAR(40) | Required |
| `received_date` | DATE | Required when completed. Warehouse calendar date. |
| `status` | VARCHAR(20) | `expected`, `inspecting`, `received`, `exception`, `cancelled` |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |
| `createdAt` | DATETIME | UTC |

### `receipt_lines`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `receiptId` | INTEGER FK | Required |
| `sku` | VARCHAR(40) | Required |
| `quantity` | INTEGER | Required, greater than zero |
| `line_result` | VARCHAR(20) | `accepted` or `exception` |

---

## Gherkin AC

### US-8.1 — Create a receipt

#### Scenario: Create an expected receipt
*   **Given** I am a signed-in Worker
*   **When** I create a receipt for P.O. number `PO-1001`
*   **Then** the API returns `201` with `status` `expected` and `version` `1`
*   **And** available inventory does not change

---

### US-8.2 — Edit an open receipt

#### Scenario: Record an accepted quantity
*   **Given** receipt `R-1` is `expected` at `version` `1`
*   **When** I add SKU `SKU-100` quantity `5` with line result `accepted` and `version` `1`
*   **Then** the API returns `200` with `status` `inspecting` and `version` `2`

---

### US-8.3 — Cancel a receipt

#### Scenario: Cancel an expected receipt
*   **Given** receipt `R-1` is `expected`
*   **When** I cancel it
*   **Then** the API returns `200` with `status` `cancelled`

#### Scenario: Duplicate cancel
*   **Given** receipt `R-1` is `cancelled`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`
*   **And** available inventory is unchanged

---

### US-8.4 — Complete inspection

#### Scenario: Complete a receipt
*   **Given** receipt `R-1` is `inspecting` with an accepted quantity `5` and `version` `2`
*   **When** I complete it with received date `2026-03-08` and `version` `2`
*   **Then** the API returns `200` with `status` `received`
*   **And** available inventory for `SKU-100` increases by `5`

#### Scenario: Received receipt cannot be edited
*   **Given** receipt `R-1` is `received`
*   **When** I change a quantity
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

#### Scenario: Received date is stable across daylight saving time
*   **Given** receipt `R-1` has received date `2026-03-08`
*   **When** the America/Chicago daylight saving transition occurs
*   **Then** reading the receipt still returns `2026-03-08`

---

## Data Ownership

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` |
| **Worker** | Create, edit, cancel expected receipts, and complete inspection |
| **Manager** | Same as Worker |
| **Public** | None |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/receipts?page=1&pageSize=25` | Worker | List |
| `POST` | `/warehouse/receipts` | Worker | Create |
| `PUT` | `/warehouse/receipts/:id` | Worker | Edit open receipt |
| `POST` | `/warehouse/receipts/:id/cancel` | Worker | Cancel expected receipt |
| `POST` | `/warehouse/receipts/:id/complete` | Worker | Finish inspection |

**Create request:**
```json
{ "po_number": "PO-1001" }
```

**Create response** `201`:
```json
{ "id": 1, "po_number": "PO-1001", "status": "expected", "version": 1 }
```

**Edit request:**
```json
{ "version": 1, "lines": [{ "sku": "SKU-100", "quantity": 5, "line_result": "accepted" }] }
```

**Cancel duplicate** `200`: `{ "id": 1, "status": "cancelled", "message": "Already cancelled." }`

**Complete request:**
```json
{ "version": 2, "received_date": "2026-03-08" }
```

**Complete response** `200`:
```json
{ "id": 1, "status": "received", "received_date": "2026-03-08", "version": 3 }
```

---

## Screen Requirements

### [View: Receipts] — route name `receipts`
*   Heading: **Receipts**
*   Primary action: **New receipt**
*   Columns: P.O. number, status, received date
*   Open receipt action: **Inspect**
*   Expected receipt action: **Cancel**
*   **Empty state:** `"No receipts yet."`

![Receipts](../docs/Ui/feature-8-receiving/dashboard-receive-stock.jpg)

![Record a receipt](../docs/Ui/feature-8-receiving/dashboard-record-receipt.jpg)

---

## Definition of Done

*   [ ] Implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests

---

## Out of Scope

*   Carrier appointments
*   Putaway path optimization
*   Public receiving board
