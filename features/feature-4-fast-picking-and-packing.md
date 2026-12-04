# Feature: Pick Lists

**Feature ID:** 4
**Branch pattern:** `feature/4-fast-picking-and-packing`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Workers pick and pack from a pick list that shows each location. A packed pick list is completed and cannot be edited.
**Depends on:** [Feature 10 — Locations](./feature-10-warehouse-location-management.md)
**Related:** [Pick lists screen](../docs/Ui/feature-4-picking/pick-lists.jpg)

---

## User Stories

### US-4.1: Create a pick list
**As a** Worker
**I want to** create a pick list whose lines show location, SKU, and quantity
**So that** I can walk the warehouse in order

**Priority:** P1
**Independent test:** Create pick list `PL-18` with location `A-12-B`
**Acceptance scenarios:** see ### US-4.1 under Gherkin AC

### US-4.2: Verify a pick
**As a** Worker
**I want to** confirm the SKU and quantity on a line
**So that** the packed set matches the list

**Priority:** P1
**Independent test:** Verify SKU `SKU-100` quantity `4` and see the line `picked`
**Acceptance scenarios:** see ### US-4.2 under Gherkin AC

### US-4.3: Cancel a pick list
**As a** Worker
**I want to** cancel an open pick list, including a repeated request
**So that** a stopped list is not packed twice

**Priority:** P1
**Independent test:** Cancel `PL-18` twice
**Acceptance scenarios:** see ### US-4.3 under Gherkin AC

### US-4.4: Complete packing
**As a** Worker
**I want to** complete packing only when every line is picked
**So that** a short list is not marked packed

**Priority:** P1
**Independent test:** Complete after all lines are picked; a later edit returns `400`
**Acceptance scenarios:** see ### US-4.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A pick list line MUST include location code, SKU, and required quantity greater than zero.
- **FR-002**: A line MUST NOT be marked `picked` when the verified SKU does not match.
- **FR-003**: A short quantity MUST set the line to `short` and MUST NOT set it to `picked`.
- **FR-004**: Edit of an open list MUST send `version`. A mismatch MUST return `409`.
- **FR-005**: Cancel of an open list MUST set status `cancelled`. A second cancel MUST return `200` `{ "message": "Already cancelled." }` and MUST NOT change lines again.
- **FR-006**: Complete MUST require every line to be `picked`. Otherwise `400` `{ "message": "Every line must be picked before packing is completed." }`.
- **FR-007**: A completed pick list MUST reject edits with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-008**: Unsigned access MUST return `401`.

---

## Assumptions

- Location codes come from Feature 10.
- This feature does not decrement inventory. Feature 5 owns balances.

---

## Edge Cases

- Verified SKU mismatch → `400` `{ "message": "SKU does not match the pick line." }`.
- Duplicate complete after `packed` → `400` completed-record message.
- Duplicate cancel → one cancel audit row.
- Missing location on a SKU → line MUST NOT be created; `400` `{ "message": "Location is required." }`.
- Calendar dates are not on the pick line. `createdAt` displays in `America/Chicago`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has an automated test before merge.
- **SC-002**: Create, verify, cancel, and complete payloads match API Requirements.
- **SC-003**: A packed pick list cannot be edited.

---

## Key Entities

- **Pick list**: Open, packed, or cancelled work for one outbound shipment.
- **Pick line**: Location, SKU, required quantity, and line status `open`, `picked`, or `short`.

---

## Initial Data Model

### `pick_lists`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `code` | VARCHAR(40) | Required, unique |
| `outboundShipmentId` | INTEGER FK | Optional |
| `status` | VARCHAR(20) | `open`, `packed`, or `cancelled` |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |
| `createdAt` | DATETIME | UTC |

### `pick_lines`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `pickListId` | INTEGER FK | Required |
| `location_code` | VARCHAR(40) | Required |
| `sku` | VARCHAR(40) | Required |
| `quantity` | INTEGER | Required, greater than zero |
| `line_status` | VARCHAR(20) | `open`, `picked`, or `short` |

---

## Gherkin AC

### US-4.1 — Create a pick list

#### Scenario: Create a pick list with a location
*   **Given** I am a signed-in Worker
*   **And** location `A-12-B` holds SKU `SKU-100`
*   **When** I create pick list `PL-18` with that SKU and quantity `4`
*   **Then** the API returns `201` with `status` `open`, location `A-12-B`, and `version` `1`

---

### US-4.2 — Verify a pick

#### Scenario: Verify a matching SKU and quantity
*   **Given** pick list `PL-18` is `open` at `version` `1`
*   **When** I verify the line with SKU `SKU-100`, quantity `4`, and `version` `1`
*   **Then** the API returns `200` and the line status is `picked`

#### Scenario: Wrong SKU is rejected
*   **Given** the line SKU is `SKU-100`
*   **When** I verify SKU `SKU-999`
*   **Then** the API returns `400` with `{ "message": "SKU does not match the pick line." }`

---

### US-4.3 — Cancel a pick list

#### Scenario: Duplicate cancel
*   **Given** pick list `PL-18` is `cancelled`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`

---

### US-4.4 — Complete packing

#### Scenario: Complete packing
*   **Given** every line on `PL-18` is `picked` and `version` is `2`
*   **When** I complete the pick list with `version` `2`
*   **Then** the API returns `200` with `status` `packed`

#### Scenario: Packed list cannot be edited
*   **Given** pick list `PL-18` is `packed`
*   **When** I change a quantity
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

---

## Data Ownership

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` |
| **Worker** | Create, verify, cancel, and complete pick lists |
| **Manager** | Same as Worker |
| **Public** | None |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/pick-lists?page=1&pageSize=25` | Worker | List |
| `POST` | `/warehouse/pick-lists` | Worker | Create |
| `POST` | `/warehouse/pick-lists/:id/lines/:lineId/verify` | Worker | Verify a line |
| `POST` | `/warehouse/pick-lists/:id/cancel` | Worker | Cancel |
| `POST` | `/warehouse/pick-lists/:id/complete` | Worker | Finish packing |

**Create request:**
```json
{ "code": "PL-18", "lines": [{ "location_code": "A-12-B", "sku": "SKU-100", "quantity": 4 }] }
```

**Create response** `201`:
```json
{ "id": 18, "code": "PL-18", "status": "open", "version": 1, "lines": [{ "id": 1, "location_code": "A-12-B", "sku": "SKU-100", "quantity": 4, "line_status": "open" }] }
```

**Verify request:**
```json
{ "version": 1, "sku": "SKU-100", "quantity": 4 }
```

**Verify response** `200`: line `line_status` `picked`, list `version` `2`.

**Cancel duplicate** `200`: `{ "id": 18, "status": "cancelled", "message": "Already cancelled." }`

**Complete request:** `{ "version": 2 }`

**Complete response** `200`: `{ "id": 18, "status": "packed", "version": 3 }`

---

## Screen Requirements

### [View: Pick lists] — route name `pick-lists`
*   Heading: **Pick lists**
*   Primary action: **New pick list**
*   Line columns: location, SKU, quantity, line status
*   Open line action: **Verify pick**
*   **Empty state:** `"No pick lists yet."`

![Pick lists](../docs/Ui/feature-4-picking/pick-lists.jpg)

---

## Definition of Done

*   [ ] Implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests

---

## Out of Scope

*   Route optimization
*   Decrementing inventory balances
*   Public pick boards
