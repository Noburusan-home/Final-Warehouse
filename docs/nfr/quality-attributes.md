# Quality attributes

App-wide non-functional targets for the warehouse application. Status **Accepted** is in force.

| Attribute | Target | Approach | How we verify | Status | Links |
|-----------|--------|----------|---------------|--------|-------|
| **Security** | **100%** of `/warehouse/*` routes require a signed-in Worker or Manager. Anonymous access is **0** routes. Missing token → `401`. Worker calling a Manager action → `403`. Unknown id → `404`. Client `createdBy` is ignored. | [ADR-0014](../adr/0014-no-public-warehouse-access.md), [ADR-0002](../adr/0002-security-and-role-architecture.md) | API tests for 401, 403, and 404 | Accepted | Feature Data Ownership |
| **Data integrity** | Product lines include a SKU. Physical quantities are integers **> 0** unless a feature allows zero (cycle count). | MySQL constraints | Gherkin validation | Accepted | [ADR-0009](../adr/0009-sku-product-identity.md) |
| **Inventory safety** | Available quantity excludes damaged, expired, uninspected returns, and receipts not yet completed. | Balance rules in Features 2, 7, 8, 9 | Gherkin | Accepted | Feature specs |
| **Auditability** | **100%** of successful create, edit, cancel, and complete actions write one `audit_events` row with the server actor. Failed validation writes **0** audit rows. | [ADR-0012](../adr/0012-audit-history.md) | Test that edit and duplicate cancel produce the expected audit count | Accepted | Feature APIs |
| **Concurrency** | Stale `version` → `409` and **0** writes. A second cancel returns `200` and applies inventory side effects **once**. | [ADR-0011](../adr/0011-optimistic-concurrency.md) | Two overlapping edits; two cancel calls | Accepted | Feature Edge Cases |
| **Performance** | p95 list and get under **200 ms** on a local MySQL set of **10,000** product lines. A primary screen shows its first page in under **2 s** on a lab laptop. | Indexes on SKU, status, and dates. No unbounded list. | Timed local query and one manual screen check | Accepted | [ADR-0013](../adr/0013-list-pagination.md) |
| **Pagination** | Every collection uses `page` and `pageSize`. Default **25**. Maximum **100**. `pageSize` **101** → `400`. The UI renders one page, not a full unbounded board. | [ADR-0013](../adr/0013-list-pagination.md) | API test for page 2 and for pageSize 101 | Accepted | Feature Screen Requirements |
| **Time and DST** | Calendar dates do not change across the `America/Chicago` DST transition. "Today" is that zone's calendar date. | [ADR-0010](../adr/0010-warehouse-timezone.md) | Fixture date `2026-03-08` stays `2026-03-08` | Accepted | Feature Edge Cases |
| **Reliability** | Rejected writes return **4xx** with `{ "message" }`. They never return an empty **200**. | Express error shape | Validation tests | Accepted | [ADR-0007](../adr/0007-rest-json-api.md) |
| **Availability** | Single lab machine. No multi-region SLA. | One MySQL, one API | N/A | Out of scope | [ADR-0001](../adr/0001-client-server-warehouse-architecture.md) |
| **Scalability** | One warehouse. No horizontal scale design. | Single database | N/A | Out of scope | [ADR-0001](../adr/0001-client-server-warehouse-architecture.md) |
| **Observability** | Access log plus error log for unhandled exceptions. | Server logs | Local run | Accepted (minimal) | [ADR-0006](../adr/0006-node-express-api.md) |
| **Usability** | Screen labels match the feature file. One vocabulary from [features/README.md](../../features/README.md). A Worker completes one primary task in **≤ 3 minutes** after sign-in. | Vuetify screens | Manual walkthrough | Accepted | Feature Screen Requirements |
| **Accessibility** | Primary actions are keyboard reachable. Icon-only buttons have an accessible name. | Vuetify | Manual | Accepted (minimal) | [ADR-0005](../adr/0005-vuetify-ui-library.md) |
| **Internationalization** | One locale, en-US. Dates display as `YYYY-MM-DD`. | No translation catalog | N/A | Out of scope | — |
| **Maintainability** | Every Gherkin scenario has a test before merge. | Spec files are the source of truth | Definition of Done | Accepted | Feature files |
