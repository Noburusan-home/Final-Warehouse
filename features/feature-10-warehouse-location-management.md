# Feature: Locations

**Feature ID:** 10
**Branch pattern:** `feature/10-warehouse-location-management`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Workers assign a SKU to a location and move it. A deactivated location cannot be edited or used for new stock.
**Depends on:** None
**Related:** [Locations screen](../docs/Ui/feature-10-locations/locations.jpg)

---

## User Stories

### US-10.1: Assign a location
**As a** Worker
**I want to** put a SKU in a location code
**So that** other Workers can find it

**Priority:** P1
**Independent test:** Assign `SKU-100` to `A-12-B` and search that SKU
**Acceptance scenarios:** see ### US-10.1 under Gherkin AC

### US-10.2: Move a product
**As a** Worker
**I want to** record a move from one location to another
**So that** the current location is the system of record

**Priority:** P1
**Independent test:** Move `SKU-100` from `A-12-B` to `B-01-A`
**Acceptance scenarios:** see ### US-10.2 under Gherkin AC

### US-10.3: Cancel a move
**As a** Worker
**I want to** cancel an open move, including a repeated request
**So that** a mistaken move does not apply twice

**Priority:** P1
**Independent test:** Cancel the same move twice and see one location change at most
**Acceptance scenarios:** see ### US-10.3 under Gherkin AC

### US-10.4: Deactivate a location
**As a** Manager
**I want to** complete deactivation of an empty location
**So that** new stock is not assigned there

**Priority:** P2
**Independent test:** Deactivate empty `C-01-A`; a later edit returns `400`
**Acceptance scenarios:** see ### US-10.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A location MUST have a unique code. Capacity MAY be omitted.
- **FR-002**: A Worker MUST assign a SKU and quantity greater than zero to an active location.
- **FR-003**: Search by SKU MUST return the current location, or `200` `{ "message": "No location is assigned." }` when none exists. Unknown SKU still returns that message rather than `404`, because the SKU may not have been slotted yet.
- **FR-004**: A move MUST name the from location, the to location, the SKU, and the quantity, and MUST send `version`.
- **FR-005**: Stale `version` MUST return `409`.
- **FR-006**: Cancel of an open move MUST restore the prior location quantities. A second cancel MUST return `200` `{ "message": "Already cancelled." }` and MUST NOT move units again.
- **FR-007**: A move that has been completed MUST reject edits with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-008**: A Manager MUST deactivate a location only when its on-hand quantity is zero. A Worker MUST receive `403`.
- **FR-009**: A deactivated location MUST reject new assignments and edits with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-010**: Unsigned access MUST return `401`. There is no public location directory.

---

## Assumptions

- Location codes are the words used on pick lists (`A-12-B`).
- Quantity at a location is the inventory balance when Feature 5 is present.

---

## Edge Cases

- Assign more than capacity → `400` `{ "message": "Location capacity would be exceeded." }`.
- Move from a location that does not hold the SKU → `400` `{ "message": "SKU is not in the from location." }`.
- Duplicate cancel → quantities unchanged after the first cancel.
- Deactivate a location that still has quantity → `400` `{ "message": "Location still has inventory." }`.
- Search is paged when listing all locations. A single SKU search returns that SKU's rows only.
- DST does not change location codes. `createdAt` displays in `America/Chicago`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has an automated test before merge.
- **SC-002**: Create, move, cancel, and deactivate JSON match API Requirements.
- **SC-003**: A repeated cancel does not move inventory twice.
- **SC-004**: Unsigned callers cannot read locations.

---

## Key Entities

- **Location**: A bin code that is active or deactivated.
- **Assignment**: Quantity of one SKU at one location.
- **Move**: Open or completed transfer between two locations.

---

## Initial Data Model

### `locations`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `code` | VARCHAR(40) | Required, unique |
| `capacity` | INTEGER | Optional, greater than zero when set |
| `status` | VARCHAR(20) | `active` or `deactivated` |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |

### `location_moves`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `sku` | VARCHAR(40) | Required |
| `quantity` | INTEGER | Required, greater than zero |
| `from_code` | VARCHAR(40) | Required |
| `to_code` | VARCHAR(40) | Required |
| `status` | VARCHAR(20) | `completed` or `cancelled` |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |
| `createdAt` | DATETIME | UTC |

A successful move is stored as `completed`. Cancel applies only before the client reloads if the move is still the latest open request. After `completed`, cancel is the idempotent case only when the same move id was already `cancelled`.

---

## Gherkin AC

### US-10.1 — Assign a location

#### Scenario: Assign a SKU to a location
*   **Given** I am a signed-in Worker
*   **And** location `A-12-B` is `active`
*   **When** I assign SKU `SKU-100` quantity `40` to `A-12-B`
*   **Then** the API returns `201` with that code, SKU, and quantity

#### Scenario: Search finds the location
*   **Given** `SKU-100` is assigned to `A-12-B`
*   **When** I search SKU `SKU-100`
*   **Then** the API returns `200` with location `A-12-B`

#### Scenario: Unsigned search is rejected
*   **Given** I am not signed in
*   **When** I search a location
*   **Then** the API returns `401` with `{ "message": "Authentication is required." }`

---

### US-10.2 — Move a product

#### Scenario: Move a SKU
*   **Given** `SKU-100` quantity `40` is at `A-12-B` and the assignment `version` is `1`
*   **When** I move quantity `10` to `B-01-A` with `version` `1`
*   **Then** the API returns `200` with `status` `completed`
*   **And** `B-01-A` shows quantity `10` for `SKU-100`

#### Scenario: Stale move is rejected
*   **Given** the assignment is at `version` `2`
*   **When** I move it with `version` `1`
*   **Then** the API returns `409`

---

### US-10.3 — Cancel a move

#### Scenario: Duplicate cancel
*   **Given** move `8` is `cancelled`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`
*   **And** location quantities do not change again

---

### US-10.4 — Deactivate a location

#### Scenario: Manager deactivates an empty location
*   **Given** I am a Manager and location `C-01-A` is `active`, empty, and at `version` `1`
*   **When** I deactivate it with `version` `1`
*   **Then** the API returns `200` with `status` `deactivated`

#### Scenario: Deactivated location cannot be edited
*   **Given** location `C-01-A` is `deactivated`
*   **When** I assign a SKU to it
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

#### Scenario: Worker cannot deactivate a location
*   **Given** I am a Worker
*   **When** I deactivate `C-01-A`
*   **Then** the API returns `403` with `{ "message": "Manager role is required." }`

---

## Data Ownership

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` |
| **Worker** | Read locations, assign SKUs, move, and cancel an open move |
| **Manager** | Worker rights, plus deactivate an empty location |
| **Public** | None. Location codes are not a public directory. |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/locations?page=1&pageSize=25` | Worker | List locations |
| `GET` | `/warehouse/locations?sku=SKU-100` | Worker | Find a SKU |
| `POST` | `/warehouse/locations` | Manager | Create a location code |
| `POST` | `/warehouse/locations/:code/assignments` | Worker | Assign a SKU |
| `POST` | `/warehouse/location-moves` | Worker | Move |
| `POST` | `/warehouse/location-moves/:id/cancel` | Worker | Cancel a move |
| `POST` | `/warehouse/locations/:code/deactivate` | Manager | Deactivate an empty location |

**Assign request:**
```json
{ "sku": "SKU-100", "quantity": 40 }
```

**Assign response** `201`:
```json
{ "location_code": "A-12-B", "sku": "SKU-100", "quantity": 40, "version": 1 }
```

**Move request:**
```json
{ "version": 1, "sku": "SKU-100", "quantity": 10, "from_code": "A-12-B", "to_code": "B-01-A" }
```

**Move response** `200`:
```json
{ "id": 8, "sku": "SKU-100", "quantity": 10, "from_code": "A-12-B", "to_code": "B-01-A", "status": "completed", "version": 1 }
```

**Cancel duplicate** `200`: `{ "id": 8, "status": "cancelled", "message": "Already cancelled." }`

**Deactivate request:** `{ "version": 1 }`

**Deactivate response** `200`:
```json
{ "code": "C-01-A", "status": "deactivated", "version": 2 }
```

---

## Screen Requirements

### [View: Locations] — route name `locations`
*   Heading: **Locations**
*   Columns: location, SKU, quantity
*   Primary action: **Move product**
*   Search field label: **SKU**
*   When a SKU has no location: `"No location is assigned."`
*   **Empty state:** `"No locations yet."`
*   One page at a time

![Locations](../docs/Ui/feature-10-locations/locations.jpg)

---

## Definition of Done

*   [ ] Implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests

---

## Out of Scope

*   Floor maps and 3D slots
*   Multi-site warehouses
*   Public location lookup
