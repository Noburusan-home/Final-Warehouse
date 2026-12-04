# Feature: Stock Alerts

**Feature ID:** 6
**Branch pattern:** `feature/6-low-stock-alerts`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Managers set a minimum. The system opens a stock alert when on-hand is below it. Resolving an alert completes it.
**Depends on:** [Feature 5 — Inventory Counts](./feature-5-inventory-accuracy.md)
**Related:** [Stock alerts screen](../docs/Ui/feature-6-low-stock/dashboard-low-stock-alerts.jpg)

---

## User Stories

### US-6.1: Set a minimum
**As a** Manager
**I want to** set the minimum on-hand for a SKU
**So that** the warehouse can see when that SKU is low

**Priority:** P1
**Independent test:** Set minimum `10` for `SKU-100`
**Acceptance scenarios:** see ### US-6.1 under Gherkin AC

### US-6.2: See a stock alert
**As a** Worker
**I want to** see a stock alert when on-hand is under the minimum
**So that** I can replenish it

**Priority:** P1
**Independent test:** On-hand `4` with minimum `10` creates one `open` alert
**Acceptance scenarios:** see ### US-6.2 under Gherkin AC

### US-6.3: Cancel a minimum
**As a** Manager
**I want to** cancel a minimum that should no longer alert
**So that** old alerts stop, and a repeated cancel is safe

**Priority:** P2
**Independent test:** Cancel the minimum twice
**Acceptance scenarios:** see ### US-6.3 under Gherkin AC

### US-6.4: Resolve an alert
**As a** Manager
**I want to** resolve an open stock alert
**So that** the completed alert stays in history and cannot be edited

**Priority:** P1
**Independent test:** Resolve alert `7`; a later edit returns `400`
**Acceptance scenarios:** see ### US-6.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: Only a Manager MUST set or edit a minimum. A Worker MUST receive `403`.
- **FR-002**: Minimum MUST be an integer zero or greater.
- **FR-003**: When on-hand for a SKU is below its active minimum, the system MUST keep one `open` stock alert for that SKU.
- **FR-004**: On-hand zero with a minimum greater than zero MUST still open an alert.
- **FR-005**: A second drop below the minimum MUST NOT create a second open alert.
- **FR-006**: Cancelling a minimum MUST set it `cancelled`. A second cancel MUST return `200` `{ "message": "Already cancelled." }` and MUST NOT delete the alert history.
- **FR-007**: A Manager MUST resolve an open alert. Status becomes `resolved`, which is completed.
- **FR-008**: A resolved alert MUST reject edits with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-009**: Workers MUST be able to read alerts. They MUST NOT resolve them.
- **FR-010**: Unsigned requests MUST return `401`.

---

## Assumptions

- On-hand is the sum of inventory balances for the SKU from Feature 5.
- Alert creation is part of reading balances after a post, not a separate clock in this spec.

---

## Edge Cases

- Minimum negative → `400`.
- Two balances under the minimum → one open alert for the SKU.
- Duplicate resolve → `400` completed-record message.
- Duplicate cancel of a minimum → one cancel audit row.
- Worker sets a minimum → `403`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has an automated test before merge.
- **SC-002**: Create, edit, cancel, and resolve JSON match API Requirements.
- **SC-003**: A SKU never has two open stock alerts.
- **SC-004**: A resolved alert cannot be edited.

---

## Key Entities

- **Minimum**: Manager-set threshold for one SKU.
- **Stock alert**: Open or resolved notice that on-hand is under the minimum.

---

## Initial Data Model

### `stock_minimums`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `sku` | VARCHAR(40) | Required, unique among active rows |
| `minimum` | INTEGER | Required, zero or greater |
| `status` | VARCHAR(20) | `active` or `cancelled` |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |

### `stock_alerts`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `sku` | VARCHAR(40) | Required |
| `on_hand` | INTEGER | Required |
| `minimum` | INTEGER | Required |
| `status` | VARCHAR(20) | `open` or `resolved` |
| `version` | INTEGER | Starts at 1 |
| `createdAt` | DATETIME | UTC, displayed in America/Chicago |

---

## Gherkin AC

### US-6.1 — Set a minimum

#### Scenario: Manager sets a minimum
*   **Given** I am a signed-in Manager
*   **When** I set the minimum for `SKU-100` to `10`
*   **Then** the API returns `201` with `status` `active` and `version` `1`

#### Scenario: Worker cannot set a minimum
*   **Given** I am a Worker
*   **When** I set a minimum
*   **Then** the API returns `403` with `{ "message": "Manager role is required." }`

---

### US-6.2 — See a stock alert

#### Scenario: On-hand under the minimum opens one alert
*   **Given** `SKU-100` has minimum `10` and on-hand `4`
*   **When** I list stock alerts
*   **Then** one alert for `SKU-100` has `status` `open`

#### Scenario: A second shortage does not open a second alert
*   **Given** an `open` alert already exists for `SKU-100`
*   **When** on-hand changes from `4` to `3`
*   **Then** there is still one `open` alert for `SKU-100`

---

### US-6.3 — Cancel a minimum

#### Scenario: Duplicate cancel
*   **Given** the minimum for `SKU-100` is `cancelled`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`

---

### US-6.4 — Resolve an alert

#### Scenario: Manager resolves an alert
*   **Given** I am a Manager and alert `7` is `open` at `version` `1`
*   **When** I resolve it with `version` `1`
*   **Then** the API returns `200` with `status` `resolved` and `version` `2`

#### Scenario: Resolved alert cannot be edited
*   **Given** alert `7` is `resolved`
*   **When** I change on-hand on the alert
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

---

## Data Ownership

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` |
| **Worker read** | Minimums and stock alerts |
| **Worker write** | None |
| **Manager write** | Set, edit, and cancel minimums. Resolve alerts. |
| **Public** | None |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `POST` | `/warehouse/stock-minimums` | Manager | Create minimum |
| `PUT` | `/warehouse/stock-minimums/:id` | Manager | Edit minimum |
| `POST` | `/warehouse/stock-minimums/:id/cancel` | Manager | Cancel minimum |
| `GET` | `/warehouse/stock-alerts?page=1&pageSize=25` | Worker | List alerts |
| `POST` | `/warehouse/stock-alerts/:id/resolve` | Manager | Complete the alert |

**Create request:**
```json
{ "sku": "SKU-100", "minimum": 10 }
```

**Create response** `201`:
```json
{ "id": 3, "sku": "SKU-100", "minimum": 10, "status": "active", "version": 1 }
```

**Edit request:** `{ "version": 1, "minimum": 12 }`

**Cancel duplicate** `200`: `{ "id": 3, "status": "cancelled", "message": "Already cancelled." }`

**Resolve request:** `{ "version": 1 }`

**Resolve response** `200`:
```json
{ "id": 7, "sku": "SKU-100", "status": "resolved", "version": 2 }
```

---

## Screen Requirements

### [View: Stock alerts] — route name `stock-alerts`
*   Heading: **Stock alerts**
*   Columns: SKU, on-hand, minimum, status
*   Manager action on an open row: **Resolve**
*   Manager action: **Set minimum**
*   **Empty state:** `"No stock alerts."`

![Stock alerts](../docs/Ui/feature-6-low-stock/dashboard-low-stock-alerts.jpg)

---

## Definition of Done

*   [ ] Implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests

---

## Out of Scope

*   Purchase suggestions and supplier email
*   Public low-stock page
