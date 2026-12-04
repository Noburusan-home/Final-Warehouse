# Warehouse feature catalog

Spec-driven source of truth. No application code may be written unless it maps to a requirement in one of these files.

**Vocabulary (use these words in UI and API):**

| Term | Meaning |
|------|---------|
| **Worker** | Signed-in floor role. Reads shared records and edits open records the feature allows. |
| **Manager** | Signed-in supervisor role. Everything a Worker can do, plus the manager-only actions named in each feature. |
| **Supplier order** | Order placed with a supplier. |
| **Outbound shipment** | Shipment leaving the warehouse. |
| **Receipt** | Inbound receiving document. |
| **Product line** | One SKU row on an order, shipment, receipt, or pick list. |
| **Pick list** | Work list for picking and packing one outbound shipment. |
| **Damage report** | Record that units of a SKU are damaged. |
| **Return** | Product coming back into the warehouse. |
| **Stock alert** | Notice that on-hand is under the minimum. |
| **Equipment** | A device the warehouse owns. |
| **Location** | A bin code such as `A-12-B`. |
| **Inventory balance** | On-hand quantity for one SKU at one location. |
| **Lot** | A dated quantity of one SKU, used for expiration. |
| **Open** | The record can still be edited. |
| **Completed** | The record is finished. Lines and totals cannot be edited. |
| **Cancelled** | The record was stopped. A second cancel does not repeat side effects. |

Do not call a Worker a "user", a "cashier", or an "admin". Do not call an outbound shipment a "game", a "row", or a "card". Screens use the headings in **Screen Requirements**.

## Catalog

| ID | File | Branch | Depends on |
|----|------|--------|------------|
| 1 | [feature-1-supplier-orders-and-shipments.md](./feature-1-supplier-orders-and-shipments.md) | `feature/1-supplier-orders-and-shipments` | — |
| 2 | [feature-2-damaged-product-handling.md](./feature-2-damaged-product-handling.md) | `feature/2-damaged-product-handling` | 1 |
| 3 | [feature-3-equipment-device-management.md](./feature-3-equipment-device-management.md) | `feature/3-equipment-device-management` | — |
| 4 | [feature-4-fast-picking-and-packing.md](./feature-4-fast-picking-and-packing.md) | `feature/4-fast-picking-and-packing` | 10 |
| 5 | [feature-5-inventory-accuracy.md](./feature-5-inventory-accuracy.md) | `feature/5-inventory-accuracy` | 10 |
| 6 | [feature-6-low-stock-alerts.md](./feature-6-low-stock-alerts.md) | `feature/6-low-stock-alerts` | 5 |
| 7 | [feature-7-product-returns.md](./feature-7-product-returns.md) | `feature/7-product-returns` | — |
| 8 | [feature-8-receiving-inspection.md](./feature-8-receiving-inspection.md) | `feature/8-receiving-inspection` | 1 |
| 9 | [feature-9-expiration-shelf-life.md](./feature-9-expiration-shelf-life.md) | `feature/9-expiration-shelf-life` | — |
| 10 | [feature-10-warehouse-location-management.md](./feature-10-warehouse-location-management.md) | `feature/10-warehouse-location-management` | — |

## Rules every feature inherits

These are restated in each feature so a file can be read alone.

- Calendar dates are warehouse-local `DATE` values in `America/Chicago`. Daylight saving time does not change a stored calendar date.
- Instants (`createdAt`, `updatedAt`, `cancelledAt`, `completedAt`) are UTC and displayed in `America/Chicago`.
- List endpoints use `page` (default 1) and `pageSize` (default 25, maximum 100).
- Editable records have `version`. An edit with a stale `version` returns `409`.
- Cancelling an open record returns `200` and status `cancelled`. Cancelling again returns `200` with `{ "message": "Already cancelled." }` and does not repeat inventory side effects.
- Editing a completed record returns `400` `{ "message": "Completed records cannot be changed." }`.
- No route under `/warehouse/` is available without signing in.
