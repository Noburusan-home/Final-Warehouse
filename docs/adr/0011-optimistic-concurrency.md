# ADR-0011: Optimistic concurrency with version

**Status:** Accepted
**Date:** 2026-12-03
**Deciders:** Warehouse spec

## Context

Two Workers can edit the same open supplier order, receipt, or count. Last-write-wins would drop one edit. Duplicate cancel requests must not apply inventory twice.

## Decision

- Each editable document has integer `version`, starting at 1.
- Create returns the new `version`.
- Edit and complete requests must send the `version` last read.
- A mismatch returns `409` `{ "message": "This record was updated by someone else. Reload and try again." }` and writes nothing.
- Cancel of an already cancelled document is idempotent: `200` and no second side effect.

## Consequences

### Positive
- Lost updates are visible instead of silent.
### Negative / tradeoffs
- Clients must reload after `409`.

## Alternatives considered

- Pessimistic row locks. Rejected for a classroom SPA.
- Last write wins. Rejected because counts and quantities would be wrong.

## Related artifacts

- Feature API Requirements
- [quality-attributes.md](../nfr/quality-attributes.md)
