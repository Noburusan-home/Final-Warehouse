# ADR-0014: No public warehouse access

**Status:** Accepted
**Date:** 2026-12-03
**Deciders:** Warehouse spec

## Context

An earlier note said some views might be readable without signing in. Warehouse quantities, suppliers, and shipments are operational data.

## Decision

- Every `/warehouse/` route requires a signed-in Worker or Manager.
- Missing or invalid token: `401` `{ "message": "Authentication is required." }`.
- There is no public schedule, public dashboard, or anonymous read model.
- A Worker who calls a Manager-only action receives `403` `{ "message": "Manager role is required." }`.
- Unknown ids return `404` `{ "message": "Not found." }`, including when the caller is signed in.

## Consequences

### Positive
- Inventory is not exposed on an unsigned page.
### Negative / tradeoffs
- A lobby display would need its own later feature. It is out of scope.

## Alternatives considered

- Public read of location codes only. Rejected so visibility rules stay one sentence: signed in, or `401`.

## Related artifacts

- [ADR-0002](./0002-security-and-role-architecture.md)
- Feature Data Ownership sections
