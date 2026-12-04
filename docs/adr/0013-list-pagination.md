# ADR-0013: Paginated list endpoints

**Status:** Accepted
**Date:** 2026-12-03
**Deciders:** Warehouse spec

## Context

Order, inventory, alert, and audit lists grow. Returning every row on one response is not bounded.

## Decision

Every collection `GET` accepts `page` (default `1`) and `pageSize` (default `25`, maximum `100`).

```json
{ "items": [], "page": 1, "pageSize": 25, "total": 0 }
```

`pageSize` above 100 returns `400` `{ "message": "pageSize must be between 1 and 100." }`.

Screens render one page at a time. They do not draw an unbounded calendar or an unbounded table.

## Consequences

### Positive
- List payloads stay small.
### Negative / tradeoffs
- Clients must request the next page.

## Alternatives considered

- Cursor tokens. Rejected to keep the classroom API to page numbers.

## Related artifacts

- Feature API Requirements
- [quality-attributes.md](../nfr/quality-attributes.md)
