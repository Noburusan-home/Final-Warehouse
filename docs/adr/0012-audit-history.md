# ADR-0012: Audit history for document changes

**Status:** Accepted
**Date:** 2026-12-03
**Deciders:** Warehouse spec

## Context

`createdBy` on the row is not enough. Managers need to see who edited, completed, or cancelled a document.

## Decision

Every successful create, edit, cancel, and complete writes one `audit_events` row:

| Field | Rule |
|-------|------|
| `actorId` | `req.user.id` |
| `action` | `create`, `edit`, `cancel`, or `complete` |
| `entity` | Table name, such as `supplier_orders` |
| `entityId` | Document id |
| `at` | UTC instant |
| `version` | Document version after the action |

The client cannot set `actorId`. Failed validation does not write an audit row.

## Consequences

### Positive
- History survives later edits.
### Negative / tradeoffs
- Extra write on every successful command.

## Alternatives considered

- Overwrite `updatedBy` only. Rejected because earlier actors would disappear.

## Related artifacts

- [ADR-0002](./0002-security-and-role-architecture.md)
- [quality-attributes.md](../nfr/quality-attributes.md)
