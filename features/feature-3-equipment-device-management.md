# Feature: Equipment

**Feature ID:** 3
**Branch pattern:** `feature/3-equipment-device-management`
**Status:** Ready
**Created:** 2026-12-03
**Input:** Workers record warehouse devices and report issues. Managers complete maintenance. Retired devices cannot be edited.
**Depends on:** None
**Related:** [Equipment screen](../docs/Ui/feature-3-equipment/equipment.jpg)

---

## User Stories

### US-3.1: Add equipment
**As a** Manager
**I want to** add a device with a type and status
**So that** the warehouse knows what equipment it has

**Priority:** P1
**Independent test:** Create scanner `Scanner 12` and read status `available`
**Acceptance scenarios:** see ### US-3.1 under Gherkin AC

### US-3.2: Report an issue
**As a** Worker
**I want to** report a device as broken
**So that** it is not handed out as available

**Priority:** P1
**Independent test:** Set `Scanner 12` to `broken` while it is open
**Acceptance scenarios:** see ### US-3.2 under Gherkin AC

### US-3.3: Cancel an issue
**As a** Worker
**I want to** cancel an issue that was reported by mistake
**So that** a working device can return to available

**Priority:** P2
**Independent test:** Cancel the same issue twice
**Acceptance scenarios:** see ### US-3.3 under Gherkin AC

### US-3.4: Complete maintenance
**As a** Manager
**I want to** mark a device maintained and available again
**So that** Workers can use it

**Priority:** P1
**Independent test:** Manager completes maintenance; Worker receives `403`
**Acceptance scenarios:** see ### US-3.4 under Gherkin AC

---

## Functional Requirements

- **FR-001**: A Manager MUST create equipment with a name and type `barcode_scanner`, `tablet`, `computer`, `label_printer`, `scale`, or `inspection_device`.
- **FR-002**: A new device MUST have status `available` and record status `open`.
- **FR-003**: A Worker MUST edit an open device only to report status `broken` or `missing`, with the current `version`.
- **FR-004**: A device in `broken`, `maintenance`, `out_of_service`, or `missing` MUST NOT be assigned as available.
- **FR-005**: A Worker MUST cancel an open issue. A second cancel MUST return `200` `{ "message": "Already cancelled." }`.
- **FR-006**: A Manager MUST complete maintenance, setting status to `available` and record status `completed`.
- **FR-007**: A Worker who completes maintenance MUST receive `403`.
- **FR-008**: A completed maintenance record MUST reject edits with `400` `{ "message": "Completed records cannot be changed." }`.
- **FR-009**: Stale `version` MUST return `409`.
- **FR-010**: A Worker MUST NOT create equipment. That action returns `403`.

---

## Assumptions

- One row is one physical device.
- Issue history is the audit log, not a second product name.

---

## Edge Cases

- Duplicate device name → `400` `{ "message": "Equipment name is already in use." }`.
- Assign a broken device → `400` `{ "message": "Equipment is not available." }`.
- Duplicate cancel of an issue → no second status change.
- Edit after maintenance is completed → `400`.
- Unsigned → `401`.

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has an automated test before merge.
- **SC-002**: Create, edit, cancel, and complete JSON match API Requirements.
- **SC-003**: Workers cannot add equipment or complete maintenance.

---

## Key Entities

- **Equipment**: A named device with a type and status.
- **Issue**: An edit that sets `broken` or `missing` while the record is open.

---

## Initial Data Model

### `equipment`

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | VARCHAR(100) | Required, unique |
| `type` | VARCHAR(40) | Required enum |
| `status` | VARCHAR(40) | `available`, `in_use`, `maintenance`, `broken`, `out_of_service`, `missing` |
| `record_status` | VARCHAR(20) | `open`, `completed`, or `cancelled` |
| `assignedTo` | INTEGER | Optional Worker id. Server-trusted. |
| `version` | INTEGER | Starts at 1 |
| `createdBy` | INTEGER | Server actor |

---

## Gherkin AC

### US-3.1 — Add equipment

#### Scenario: Manager adds equipment
*   **Given** I am a signed-in Manager
*   **When** I add equipment named `Scanner 12` of type `barcode_scanner`
*   **Then** the API returns `201` with `status` `available`, `record_status` `open`, and `version` `1`

#### Scenario: Worker cannot add equipment
*   **Given** I am a signed-in Worker
*   **When** I add equipment
*   **Then** the API returns `403` with `{ "message": "Manager role is required." }`

---

### US-3.2 — Report an issue

#### Scenario: Worker reports a device broken
*   **Given** `Scanner 12` is `available` at `version` `1`
*   **When** I edit it with `version` `1` and status `broken`
*   **Then** the API returns `200` with `status` `broken` and `version` `2`

---

### US-3.3 — Cancel an issue

#### Scenario: Duplicate cancel
*   **Given** the issue on `Scanner 12` is `cancelled`
*   **When** I cancel it again
*   **Then** the API returns `200` with `{ "message": "Already cancelled." }`

---

### US-3.4 — Complete maintenance

#### Scenario: Manager completes maintenance
*   **Given** I am a Manager and `Scanner 12` is `maintenance` at `version` `3`
*   **When** I complete it with `version` `3`
*   **Then** the API returns `200` with `status` `available` and `record_status` `completed`

#### Scenario: Completed equipment record cannot be edited
*   **Given** `Scanner 12` has `record_status` `completed`
*   **When** I change the type
*   **Then** the API returns `400` with `{ "message": "Completed records cannot be changed." }`

---

## Data Ownership

| Rule | Requirement |
|------|-------------|
| **Unsigned** | `401` |
| **Worker read** | All equipment |
| **Worker write** | Report `broken` or `missing`, and cancel an open issue |
| **Manager write** | Create equipment and complete maintenance |
| **Public** | None |

---

## API Requirements

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `GET` | `/warehouse/equipment?page=1&pageSize=25` | Worker | List |
| `POST` | `/warehouse/equipment` | Manager | Create |
| `PUT` | `/warehouse/equipment/:id` | Worker | Report issue |
| `POST` | `/warehouse/equipment/:id/cancel` | Worker | Cancel issue |
| `POST` | `/warehouse/equipment/:id/complete` | Manager | Finish maintenance |

**Create request:**
```json
{ "name": "Scanner 12", "type": "barcode_scanner" }
```

**Create response** `201`:
```json
{ "id": 12, "name": "Scanner 12", "type": "barcode_scanner", "status": "available", "record_status": "open", "version": 1 }
```

**Edit request:**
```json
{ "version": 1, "status": "broken" }
```

**Cancel duplicate response** `200`:
```json
{ "id": 12, "record_status": "cancelled", "message": "Already cancelled." }
```

**Complete request:**
```json
{ "version": 3 }
```

**Complete response** `200`:
```json
{ "id": 12, "status": "available", "record_status": "completed", "version": 4 }
```

---

## Screen Requirements

### [View: Equipment] — route name `equipment`
*   Heading: **Equipment**
*   Manager action: **Add equipment**
*   Columns: name, type, status
*   Worker action on an available row: **Report issue**
*   **Empty state:** `"No equipment yet."`

![Equipment](../docs/Ui/feature-3-equipment/equipment.jpg)

---

## Definition of Done

*   [ ] Implemented per this spec
*   [ ] Success Criteria met
*   [ ] Gherkin scenarios have automated tests

---

## Out of Scope

*   Purchase orders for devices
*   GPS tracking
*   Public device list
