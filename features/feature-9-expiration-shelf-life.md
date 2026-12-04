# Feature: Lots and Expiration

**Feature ID:** 9
**Branch pattern:** `feature/9-expiration-shelf-life`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Workers record a lot expiration date. The warehouse warns before expiry and blocks expired lots from outbound shipments.
**Depends on:** None
**Related:** [Expiration screen](../docs/Ui/feature-9-expiration/expiration.jpg), [ADR-0010](../docs/adr/0010-warehouse-timezone.md)

---

## User Stories

### US-9.1: Record a lot
**As a** Worker
**I want to** save an expiration date for a SKU quantity
**So that** the warehouse can tell fresh units from expired units

**Priority:** P1
**Independent test:** Create a lot expiring `2026-12-20` and read status `warning` when today is within 30 days
**Acceptance scenarios:** see ### US-9.1 under Gherkin AC

### US-9.2: Edit an open lot
**As a** Worker
**I want to** correct an expiration date before the lot is closed
**So that** a bad label date can be fixed

**Priority:** P1
**Independent test:** Change the date with the current version
**Acceptance scenarios:** see ### US-9.2 under Gherkin AC

### US-9.3: Cancel a lot
**As a** Worker
**I want to** cancel a lot entered by mistake, including a repeated cancel
**So that** the SKU is not blocked forever

**Priority:** P1
**Independent test:** Cancel twice
**Acceptance scenarios:** see ### US-9.3 under Gherkin AC

### US-9.4: Close an expired lot
**As a** Manager
**I want to** complete an expired lot so it cannot ship
**So that** expired units leave available inventory once

**Priority:** P1
**Independent test:** Complete an expired lot; a later edit returns `400`
**Acceptance scenarios:** see ### US-9.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A lot MUST include SKU, quantity greater than zero, and either an expiration date or expiration status `none`.
- **FR-002**: Status `none` MUST NOT block an outbound shipment.
- **FR-003**: If the expiration date is before today in `America/Chicago`, status MUST be `expired`.
- **FR-004**: If the expiration date is today or within the next 30 days, status MUST be `warning`.
- **FR-005**: Otherwise a dated lot MUST be `ok`.
- **FR-006**: "Today" MUST be the calendar date in `America/Chicago`. The spring daylight saving transition MUST NOT move an expiration date of `2026-03-08` to another day.
- **FR-007**: An `expired` lot MUST NOT be placed on an outbound shipment.
- **FR-008**: A Worker MUST edit an open lot with `version`. Stale version MUST return `409`.
- **FR-009**: Cancel MUST set status `cancelled`. A second cancel MUST return `200` `{ "message": "Already cancelled." }`.
- **FR-010**: A Manager MUST complete an expired lot, removing its quantity from available inventory once. A Worker MUST receive `403`.
- **FR-011**: A completed lot MUST reject edits with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-012**: Unsigned access MUST return `401`.

---

## Assumptions

- Warning window is 30 days unless the lot sets `warning_days`.
- Available inventory is the Feature 5 balance when present.

---

## Edge Cases

- Expiration date equal to today → `warning`, not `expired`.
- Date `2026-03-08` is unchanged by DST.
- Duplicate complete → `400` and available quantity is not reduced twice.
- SKU with status `none` can ship.
- Unknown lot → `404`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has an automated test before merge.
- **SC-002**: Create, edit, cancel, and complete JSON match API Requirements.
- **SC-003**: An expired lot cannot be added to an outbound shipment.
- **SC-004**: The expiration calendar date does not change across daylight saving time.

---

## Key Entities

- **Lot**: A quantity of one SKU with an expiration date or status `none`.
- **Expiration status**: `ok`, `warning`, `expired`, `none`, or `cancelled`. Completed lots also have record status `completed`.

---

## Initial Data Model

### `lots`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `sku` | VARCHAR(40) | Required |
| `quantity` | INTEGER | Required, greater than zero |
| `expiration_date` | DATE | Optional. Warehouse calendar date. |
| `warning_days` | INTEGER | Default 30 |
| `expiration_status` | VARCHAR(20) | `ok`, `warning`, `expired`, `none`, `cancelled` |
| `record_status` | VARCHAR(20) | `open` or `completed` |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |

---

## Gherkin AC

### US-9.1 — Record a lot

#### Scenario: A date inside 30 days is a warning
*   **Given** today in America/Chicago is `2026-12-01`
*   **And** I am a signed-in Worker
*   **When** I create a lot for `SKU-100` quantity `6` expiring `2026-12-20`
*   **Then** the API returns `201` with `expiration_status` `warning` and `version` `1`

#### Scenario: Daylight saving does not change the expiration date
*   **Given** a lot expires `2026-03-08`
*   **When** the America/Chicago daylight saving transition occurs
*   **Then** reading the lot still returns expiration date `2026-03-08`

---

### US-9.2 — Edit an open lot

#### Scenario: Correct the expiration date
*   **Given** lot `2` is `open` at `version` `1`
*   **When** I send expiration date `2027-01-15` and `version` `1`
*   **Then** the API returns `200` with that date and `version` `2`

---

### US-9.3 — Cancel a lot

#### Scenario: Duplicate cancel
*   **Given** lot `2` is `cancelled`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`

---

### US-9.4 — Close an expired lot

#### Scenario: Expired lot cannot ship
*   **Given** lot `2` has `expiration_status` `expired`
*   **When** a Worker adds `SKU-100` from that lot to an outbound shipment
*   **Then** the API returns `400` with `{ "message": "Expired lots cannot be shipped." }`

#### Scenario: Manager completes an expired lot
*   **Given** I am a Manager and lot `2` is `expired` at `version` `1` with quantity `6`
*   **When** I complete it with `version` `1`
*   **Then** the API returns `200` with `record_status` `completed`
*   **And** available inventory decreases by `6` once

#### Scenario: Completed lot cannot be edited
*   **Given** lot `2` is `completed`
*   **When** I change the expiration date
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

---

## Data Ownership

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` |
| **Worker** | Create, edit, and cancel open lots. Read all lots. |
| **Manager** | Worker rights, plus complete an expired lot |
| **Public** | None |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/lots?page=1&pageSize=25` | Worker | List |
| `POST` | `/warehouse/lots` | Worker | Create |
| `PUT` | `/warehouse/lots/:id` | Worker | Edit open lot |
| `POST` | `/warehouse/lots/:id/cancel` | Worker | Cancel |
| `POST` | `/warehouse/lots/:id/complete` | Manager | Remove an expired lot from available inventory |

**Create request:**
```json
{ "sku": "SKU-100", "quantity": 6, "expiration_date": "2026-12-20" }
```

**Create response** `201`:
```json
{ "id": 2, "sku": "SKU-100", "quantity": 6, "expiration_date": "2026-12-20", "expiration_status": "warning", "record_status": "open", "version": 1 }
```

**Edit request:** `{ "version": 1, "expiration_date": "2027-01-15" }`

**Cancel duplicate** `200`: `{ "id": 2, "expiration_status": "cancelled", "message": "Already cancelled." }`

**Complete request:** `{ "version": 1 }`

**Complete response** `200`:
```json
{ "id": 2, "expiration_status": "expired", "record_status": "completed", "version": 2 }
```

---

## Screen Requirements

### [View: Expiration] — route name `expiration`
*   Heading: **Expiration**
*   Primary action: **New lot**
*   Columns: SKU, expiration date, expiration status
*   Status words are `ok`, `warning`, `expired`, `none`, and `cancelled`
*   **Empty state:** `"No lots yet."`

![Expiration](../docs/Ui/feature-9-expiration/expiration.jpg)

---

## Definition of Done

*   [ ] Implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests

---

## Out of Scope

*   FEFO picking algorithms
*   Supplier recall notices
*   Public expiry page
