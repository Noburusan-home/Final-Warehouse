# Feature: Returns

**Feature ID:** 7
**Branch pattern:** `feature/7-product-returns`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Workers record a return. Managers complete inspection with a disposition. Returned units are not available until reshelved.
**Depends on:** None
**Related:** [Returns screen](../docs/Ui/feature-7-returns/returns.jpg)

---

## User Stories

### US-7.1: Record a return
**As a** Worker
**I want to** record a returned SKU, quantity, reason, and condition
**So that** the units wait for inspection

**Priority:** P1
**Independent test:** Record `SKU-100` condition `damaged` and see disposition `awaiting_inspection`
**Acceptance scenarios:** see ### US-7.1 under Gherkin AC

### US-7.2: Edit an open return
**As a** Worker
**I want to** correct the condition before inspection is completed
**So that** the Manager sees the right condition

**Priority:** P1
**Independent test:** Edit condition with the current version
**Acceptance scenarios:** see ### US-7.2 under Gherkin AC

### US-7.3: Cancel a return
**As a** Worker
**I want to** cancel a return recorded by mistake, including a repeated request
**So that** units are not inspected twice

**Priority:** P1
**Independent test:** Cancel twice
**Acceptance scenarios:** see ### US-7.3 under Gherkin AC

### US-7.4: Complete inspection
**As a** Manager
**I want to** set a disposition and finish the return
**So that** only reshelved units become available

**Priority:** P1
**Independent test:** Disposition `reshelve` increases available quantity once
**Acceptance scenarios:** see ### US-7.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A return MUST include SKU, quantity greater than zero, reason, and condition `new`, `used`, `damaged`, `defective`, or `unusable`.
- **FR-002**: A new return MUST have disposition `awaiting_inspection` and status `open`. It MUST NOT increase available inventory.
- **FR-003**: Original order number MAY be omitted.
- **FR-004**: A Worker MUST edit an open return with `version`. Stale version MUST return `409`.
- **FR-005**: Cancel of an open return MUST set `cancelled`. A second cancel MUST return `200` `{ "message": "Already cancelled." }` and MUST NOT change inventory.
- **FR-006**: Only a Manager MUST complete a return with disposition `reshelve`, `repair`, `return_to_supplier`, `dispose`, or `destroyed`.
- **FR-007**: Only disposition `reshelve` MUST add the quantity to available inventory, and only once.
- **FR-008**: A completed return MUST reject edits with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-009**: Unsigned access MUST return `401`.

---

## Assumptions

- Available inventory is the Feature 5 balance when that feature exists.
- A missing original order number is allowed. The screen shows a warning, not an error.

---

## Edge Cases

- Missing condition → `400`.
- Duplicate complete → `400` and available quantity does not increase again.
- Duplicate cancel → no inventory change.
- Worker completes inspection → `403`.
- `createdAt` displays in `America/Chicago`. There is no separate calendar date.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has an automated test before merge.
- **SC-002**: Create, edit, cancel, and complete JSON match API Requirements.
- **SC-003**: Available inventory increases only for one successful `reshelve`.

---

## Key Entities

- **Return**: Open, completed, or cancelled record of units coming back.
- **Disposition**: Inspection outcome set by a Manager.

---

## Initial Data Model

### `returns`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `sku` | VARCHAR(40) | Required |
| `quantity` | INTEGER | Required, greater than zero |
| `reason` | VARCHAR(200) | Required |
| `condition` | VARCHAR(40) | Required enum |
| `original_order_number` | VARCHAR(40) | Optional |
| `disposition` | VARCHAR(40) | `awaiting_inspection` until completed |
| `status` | VARCHAR(20) | `open`, `completed`, or `cancelled` |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |
| `createdAt` | DATETIME | UTC |

---

## Gherkin AC

### US-7.1 — Record a return

#### Scenario: Record a return awaiting inspection
*   **Given** I am a signed-in Worker
*   **When** I record SKU `SKU-100`, quantity `1`, reason `Wrong item`, condition `damaged`
*   **Then** the API returns `201` with `disposition` `awaiting_inspection`, `status` `open`, and `version` `1`
*   **And** available inventory does not increase

---

### US-7.2 — Edit an open return

#### Scenario: Edit the condition
*   **Given** return `4` is `open` at `version` `1`
*   **When** I send condition `used` and `version` `1`
*   **Then** the API returns `200` with condition `used` and `version` `2`

---

### US-7.3 — Cancel a return

#### Scenario: Duplicate cancel
*   **Given** return `4` is `cancelled`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`

---

### US-7.4 — Complete inspection

#### Scenario: Manager reshelves a return
*   **Given** I am a Manager and return `4` is `open` at `version` `1` with quantity `1`
*   **When** I complete it with disposition `reshelve` and `version` `1`
*   **Then** the API returns `200` with `status` `completed`
*   **And** available inventory for that SKU increases by `1`

#### Scenario: Completed return cannot be edited
*   **Given** return `4` is `completed`
*   **When** I change the quantity
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

#### Scenario: Worker cannot complete inspection
*   **Given** I am a Worker
*   **When** I complete return `4`
*   **Then** the API returns `403` with `{ "message": "Manager role is required." }`

---

## Data Ownership

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` |
| **Worker** | Create, edit, and cancel open returns. Read all returns. |
| **Manager** | Worker rights, plus complete inspection |
| **Public** | None |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/returns?page=1&pageSize=25` | Worker | List |
| `POST` | `/warehouse/returns` | Worker | Create |
| `PUT` | `/warehouse/returns/:id` | Worker | Edit open return |
| `POST` | `/warehouse/returns/:id/cancel` | Worker | Cancel |
| `POST` | `/warehouse/returns/:id/complete` | Manager | Finish inspection |

**Create request:**
```json
{ "sku": "SKU-100", "quantity": 1, "reason": "Wrong item", "condition": "damaged" }
```

**Create response** `201`:
```json
{ "id": 4, "sku": "SKU-100", "quantity": 1, "condition": "damaged", "disposition": "awaiting_inspection", "status": "open", "version": 1 }
```

**Edit request:** `{ "version": 1, "condition": "used" }`

**Cancel duplicate** `200`: `{ "id": 4, "status": "cancelled", "message": "Already cancelled." }`

**Complete request:** `{ "version": 1, "disposition": "reshelve" }`

**Complete response** `200`:
```json
{ "id": 4, "status": "completed", "disposition": "reshelve", "version": 2 }
```

---

## Screen Requirements

### [View: Returns] — route name `returns`
*   Heading: **Returns**
*   Primary action: **Record return**
*   Columns: SKU, condition, disposition
*   If original order number is empty, show `"Original order number was not provided."`
*   Manager action on an open row: **Complete inspection**
*   **Empty state:** `"No returns yet."`

![Returns](../docs/Ui/feature-7-returns/returns.jpg)

---

## Definition of Done

*   [ ] Implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests

---

## Out of Scope

*   Refund payment
*   Customer accounts
*   Public return tracking
