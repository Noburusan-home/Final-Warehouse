# Feature: Inventory Counts

**Feature ID:** 5
**Branch pattern:** `feature/5-inventory-accuracy`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Workers record a physical count. Managers post the adjustment. A posted count cannot be edited.
**Depends on:** [Feature 10 — Locations](./feature-10-warehouse-location-management.md)
**Related:** [Inventory screen](../docs/Ui/feature-5-inventory/dashboard-inventory-overview.jpg)

---

## User Stories

### US-5.1: Record a count
**As a** Worker
**I want to** record the quantity I counted for a SKU at a location
**So that** the warehouse can compare it with the inventory balance

**Priority:** P1
**Independent test:** Count `SKU-100` at `A-12-B` as `9` against expected `10`
**Acceptance scenarios:** see ### US-5.1 under Gherkin AC

### US-5.2: Edit an open count
**As a** Worker
**I want to** correct a count before it is posted
**So that** a mis-key is not posted

**Priority:** P1
**Independent test:** Change counted quantity with the current version
**Acceptance scenarios:** see ### US-5.2 under Gherkin AC

### US-5.3: Cancel a count
**As a** Worker
**I want to** cancel an open count, including a repeated cancel
**So that** a discarded count does not change the balance

**Priority:** P1
**Independent test:** Cancel twice and see the balance unchanged
**Acceptance scenarios:** see ### US-5.3 under Gherkin AC

### US-5.4: Post an adjustment
**As a** Manager
**I want to** post a count so the inventory balance matches the count
**So that** shipping uses the verified quantity

**Priority:** P1
**Independent test:** Manager posts; Worker receives `403`; a later edit returns `400`
**Acceptance scenarios:** see ### US-5.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A count MUST include SKU, location code, expected quantity, and counted quantity. Counted quantity MAY be zero.
- **FR-002**: The difference MUST equal counted quantity minus expected quantity.
- **FR-003**: A Worker MUST edit an open count with the current `version`. Stale version MUST return `409`.
- **FR-004**: Cancel MUST leave the inventory balance unchanged. A second cancel MUST return `200` `{ "message": "Already cancelled." }`.
- **FR-005**: Only a Manager MUST post a count. Posting MUST set the inventory balance to the counted quantity and status `posted`.
- **FR-006**: A Worker who posts MUST receive `403` `{ "message": "Manager role is required." }`.
- **FR-007**: A posted count MUST reject edits with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-008**: Count date MUST be a warehouse calendar date in `America/Chicago` and MUST NOT change across daylight saving time.
- **FR-009**: List results MUST be paged. Unsigned requests MUST return `401`.

---

## Assumptions

- Expected quantity is the current inventory balance at that location.
- Available quantity excludes damaged, expired, and uninspected units recorded by other features.

---

## Edge Cases

- Counted quantity negative → `400` `{ "message": "Counted quantity cannot be negative." }`.
- Duplicate post → `400` completed-record message.
- Duplicate cancel → balance unchanged, one cancel audit row.
- Date `2026-03-08` remains `2026-03-08` across DST.
- Unknown SKU → `404`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has an automated test before merge.
- **SC-002**: Create, edit, cancel, and post JSON match API Requirements.
- **SC-003**: Only a posted count changes the inventory balance.
- **SC-004**: A posted count cannot be edited.

---

## Key Entities

- **Inventory count**: Open, posted, or cancelled comparison of expected and counted quantity.
- **Inventory balance**: On-hand quantity of one SKU at one location.

---

## Initial Data Model

### `inventory_balances`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `sku` | VARCHAR(40) | Required |
| `location_code` | VARCHAR(40) | Required |
| `on_hand` | INTEGER | Required, zero or greater |
| Unique | (`sku`, `location_code`) | One balance per SKU and location |

### `inventory_counts`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `sku` | VARCHAR(40) | Required |
| `location_code` | VARCHAR(40) | Required |
| `count_date` | DATE | Required. Warehouse calendar date. |
| `expected_quantity` | INTEGER | Required |
| `counted_quantity` | INTEGER | Required, zero or greater |
| `difference` | INTEGER | counted minus expected |
| `status` | VARCHAR(20) | `open`, `posted`, or `cancelled` |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |

---

## Gherkin AC

### US-5.1 — Record a count

#### Scenario: Record a physical count
*   **Given** I am a signed-in Worker
*   **And** SKU `SKU-100` at `A-12-B` has on-hand `10`
*   **When** I record counted quantity `9` on count date `2026-03-08`
*   **Then** the API returns `201` with `difference` `-1`, `status` `open`, and `version` `1`
*   **And** on-hand is still `10`

---

### US-5.2 — Edit an open count

#### Scenario: Correct the counted quantity
*   **Given** count `5` is `open` at `version` `1`
*   **When** I send counted quantity `10` and `version` `1`
*   **Then** the API returns `200` with `difference` `0` and `version` `2`

#### Scenario: Stale version is rejected
*   **Given** count `5` is at `version` `2`
*   **When** I edit with `version` `1`
*   **Then** the API returns `409`

---

### US-5.3 — Cancel a count

#### Scenario: Duplicate cancel does not change the balance
*   **Given** count `5` is `cancelled` and on-hand is `10`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`
*   **And** on-hand is still `10`

---

### US-5.4 — Post an adjustment

#### Scenario: Manager posts the count
*   **Given** I am a Manager and count `5` is `open` with counted quantity `9` and `version` `1`
*   **When** I post it with `version` `1`
*   **Then** the API returns `200` with `status` `posted`
*   **And** on-hand for that SKU and location is `9`

#### Scenario: Worker cannot post
*   **Given** I am a Worker
*   **When** I post count `5`
*   **Then** the API returns `403` with `{ "message": "Manager role is required." }`

#### Scenario: Posted count cannot be edited
*   **Given** count `5` is `posted`
*   **When** I change the counted quantity
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

#### Scenario: Count date is stable across daylight saving time
*   **Given** count `5` has count date `2026-03-08`
*   **When** the America/Chicago daylight saving transition occurs
*   **Then** reading the count still returns `2026-03-08`

---

## Data Ownership

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` |
| **Worker** | Read balances and counts. Create, edit, and cancel open counts. |
| **Manager** | Worker rights, plus post |
| **Public** | None. Balances are not readable without signing in. |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/balances?page=1&pageSize=25` | Worker | List balances |
| `POST` | `/warehouse/counts` | Worker | Create |
| `PUT` | `/warehouse/counts/:id` | Worker | Edit open count |
| `POST` | `/warehouse/counts/:id/cancel` | Worker | Cancel |
| `POST` | `/warehouse/counts/:id/post` | Manager | Post adjustment |

**Create request:**
```json
{ "sku": "SKU-100", "location_code": "A-12-B", "count_date": "2026-03-08", "counted_quantity": 9 }
```

**Create response** `201`:
```json
{ "id": 5, "sku": "SKU-100", "location_code": "A-12-B", "count_date": "2026-03-08", "expected_quantity": 10, "counted_quantity": 9, "difference": -1, "status": "open", "version": 1 }
```

**Edit request:** `{ "version": 1, "counted_quantity": 10 }`

**Cancel duplicate** `200`: `{ "id": 5, "status": "cancelled", "message": "Already cancelled." }`

**Post request:** `{ "version": 1 }`

**Post response** `200`:
```json
{ "id": 5, "status": "posted", "version": 2, "balance": { "sku": "SKU-100", "location_code": "A-12-B", "on_hand": 9 } }
```

---

## Screen Requirements

### [View: Inventory balances] — route name `balances`
*   Heading: **Inventory balances**
*   Columns: SKU, location, on-hand
*   Primary action: **Record count**
*   **Empty state:** `"No inventory balances yet."`
*   One page at a time

![Inventory balances](../docs/Ui/feature-5-inventory/dashboard-inventory-overview.jpg)

---

## Definition of Done

*   [ ] Implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests

---

## Out of Scope

*   Multi-warehouse balances
*   Automatic recount scheduling
*   Public inventory lookup
