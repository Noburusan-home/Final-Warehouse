# Feature: Damaged Product Handling

**Feature ID:** 2
**Branch pattern:** `feature/2-damaged-product-handling`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Workers report damaged units. Managers set the final disposition. Completed reports cannot be edited.
**Depends on:** [Feature 1 — Supplier Orders and Outbound Shipments](./feature-1-supplier-orders-and-shipments.md)
**Related:** [Damage reports screen](../docs/Ui/feature-2-damage/damage-reports.jpg), [ADR-0011](../docs/adr/0011-optimistic-concurrency.md)

---

## User Stories

### US-2.1: Report damaged product
**As a** Worker
**I want to** report a SKU, quantity, and reason
**So that** damaged units are not treated as available

**Priority:** P1
**Independent test:** Create a damage report for `SKU-100` quantity `3` and read disposition `under_review`
**Acceptance scenarios:** see ### US-2.1 under Gherkin AC

### US-2.2: Edit an open damage report
**As a** Worker
**I want to** correct the quantity while the report is under review
**So that** the count matches the floor

**Priority:** P1
**Independent test:** Edit quantity with the current version
**Acceptance scenarios:** see ### US-2.2 under Gherkin AC

### US-2.3: Cancel a damage report
**As a** Worker
**I want to** cancel a report that was opened by mistake
**So that** available inventory is not reduced

**Priority:** P1
**Independent test:** Cancel once and again; available quantity changes only on the first cancel if it had been reduced, and the second call is idempotent
**Acceptance scenarios:** see ### US-2.3 under Gherkin AC

### US-2.4: Set disposition
**As a** Manager
**I want to** complete a damage report with a disposition
**So that** the warehouse has one outcome for those units

**Priority:** P1
**Independent test:** Manager sets `dispose` and a Worker receives `403` for the same action
**Acceptance scenarios:** see ### US-2.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A Worker MUST create a damage report with SKU, integer quantity greater than zero, and a reason from `broken`, `wet`, `defective`, `missing_parts`, `damaged_packaging`, `expired`, `contaminated`, `unusable`, `unknown`.
- **FR-002**: A new report MUST have disposition `under_review` and status `open`.
- **FR-003**: A Worker MUST edit an open report only with the current `version`.
- **FR-004**: Stale `version` MUST return `409` and MUST NOT write.
- **FR-005**: A Worker MUST cancel an open report. A second cancel MUST return `200` `{ "message": "Already cancelled." }` and MUST NOT change inventory again.
- **FR-006**: A Manager MUST complete a report by setting disposition to `repair`, `return_to_supplier`, `reshelve`, `dispose`, or `destroyed`.
- **FR-007**: A Worker completing a report MUST receive `403` `{ "message": "Manager role is required." }`.
- **FR-008**: Disposition `dispose` or `destroyed` MUST remove that quantity from available inventory once. `reshelve` MUST leave the units available.
- **FR-009**: A completed report MUST reject edit and cancel with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-010**: Unsigned access MUST return `401`.

---

## Assumptions

- The SKU already exists.
- A damage report MAY omit a supplier order id.
- Available inventory is the Feature 5 balance when that feature is present. Until then, this feature records the quantity to remove.

---

## Edge Cases

- Quantity `0` or a missing reason → `400`.
- Partial quantity of a shipment → record only the damaged quantity.
- Duplicate cancel → one inventory reversal at most, one cancel audit row.
- Edit after disposition is set → `400` `Completed records cannot be changed.`
- Worker calls complete → `403`.
- DST does not apply to this document except `createdAt`, which displays in `America/Chicago`.
- Unknown id → `404`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has an automated test before merge.
- **SC-002**: Create, edit, cancel, and complete payloads match API Requirements.
- **SC-003**: A repeated cancel does not remove available units twice.
- **SC-004**: Only a Manager can complete disposition.

---

## Key Entities

- **Damage report**: Open, completed, or cancelled record for damaged units of one SKU.
- **Disposition**: Outcome set by a Manager when the report is completed.
- **Worker** and **Manager**: Roles in Data Ownership.

---

## Initial Data Model

### `damage_reports`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `sku` | VARCHAR(40) | Required |
| `quantity` | INTEGER | Required, greater than zero |
| `reason` | VARCHAR(40) | Required enum in FR-001 |
| `description` | VARCHAR(500) | Optional |
| `disposition` | VARCHAR(40) | `under_review` until completed |
| `status` | VARCHAR(20) | `open`, `completed`, or `cancelled` |
| `supplierOrderId` | INTEGER FK | Optional |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |
| `createdAt` | DATETIME | UTC |

### Associations

- A damage report may belong to one supplier order.

---

## Gherkin AC

### US-2.1 — Report damaged product

#### Scenario: Create a damage report
*   **Given** I am a signed-in Worker
*   **When** I report SKU `SKU-100`, quantity `3`, reason `broken`
*   **Then** the API returns `201` with `status` `open`, `disposition` `under_review`, and `version` `1`

---

### US-2.2 — Edit an open damage report

#### Scenario: Edit quantity
*   **Given** damage report `9` is `open` at `version` `1`
*   **When** I send quantity `2` and `version` `1`
*   **Then** the API returns `200` with quantity `2` and `version` `2`

#### Scenario: Stale edit is rejected
*   **Given** damage report `9` is at `version` `2`
*   **When** I edit with `version` `1`
*   **Then** the API returns `409`

---

### US-2.3 — Cancel a damage report

#### Scenario: Cancel an open damage report
*   **Given** damage report `9` is `open`
*   **When** I cancel it
*   **Then** the API returns `200` with `status` `cancelled`

#### Scenario: Duplicate cancel
*   **Given** damage report `9` is `cancelled`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`
*   **And** available inventory is not changed a second time

---

### US-2.4 — Set disposition

#### Scenario: Manager completes disposition
*   **Given** I am a signed-in Manager
*   **And** damage report `9` is `open` at `version` `1`
*   **When** I complete it with disposition `dispose` and `version` `1`
*   **Then** the API returns `200` with `status` `completed` and `disposition` `dispose`

#### Scenario: Worker cannot complete disposition
*   **Given** I am a signed-in Worker
*   **When** I complete damage report `9`
*   **Then** the API returns `403` with `{ "message": "Manager role is required." }`

#### Scenario: Completed report cannot be edited
*   **Given** damage report `9` is `completed`
*   **When** I change the quantity
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

---

## Data Ownership

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` |
| **Worker read** | All damage reports |
| **Worker write** | Create, edit, and cancel while `open` |
| **Manager write** | Worker rights, plus complete disposition |
| **Completed** | No edit and no cancel |
| **Unknown id** | `404` |
| **Public** | None |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/damage-reports?page=1&pageSize=25` | Worker | List |
| `POST` | `/warehouse/damage-reports` | Worker | Create |
| `PUT` | `/warehouse/damage-reports/:id` | Worker | Edit open report |
| `POST` | `/warehouse/damage-reports/:id/cancel` | Worker | Cancel |
| `POST` | `/warehouse/damage-reports/:id/complete` | Manager | Set disposition |

**Create request:**
```json
{ "sku": "SKU-100", "quantity": 3, "reason": "broken", "description": "Corner crushed" }
```

**Create response** `201`:
```json
{ "id": 9, "sku": "SKU-100", "quantity": 3, "reason": "broken", "disposition": "under_review", "status": "open", "version": 1 }
```

**Edit request:**
```json
{ "version": 1, "quantity": 2 }
```

**Cancel response** `200`: `{ "id": 9, "status": "cancelled", "version": 2 }`

**Duplicate cancel** `200`: `{ "id": 9, "status": "cancelled", "message": "Already cancelled." }`

**Complete request:**
```json
{ "version": 1, "disposition": "dispose" }
```

**Complete response** `200`:
```json
{ "id": 9, "status": "completed", "disposition": "dispose", "version": 2 }
```

---

## Screen Requirements

### [View: Damage reports] — route name `damage-reports`
*   Heading: **Damage reports**
*   Primary action: **Report damage**
*   Columns: SKU, quantity, reason, disposition
*   Open rows: **Edit** and **Cancel**
*   Managers also see **Set disposition** on open rows
*   **Empty state:** `"No damage reports yet."`

![Damage reports](../docs/Ui/feature-2-damage/damage-reports.jpg)

---

## Definition of Done

*   [ ] Implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests
*   [ ] References updated if code exists

---

## Out of Scope

*   Customer refunds
*   Photo attachments
*   Editing a completed disposition
