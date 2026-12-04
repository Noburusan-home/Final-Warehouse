# ADR-0010: Warehouse timezone America/Chicago

**Status:** Accepted
**Date:** 2026-12-03
**Deciders:** Warehouse spec

## Context

Order dates, ship dates, expiration dates, and "today" for overdue and expiry checks were not tied to a timezone. A daylight saving transition can make a timestamp look like the previous or next calendar day.

## Decision

- The warehouse timezone is `America/Chicago`.
- Business dates are MySQL `DATE` values, not timestamps. DST does not change them.
- "Today" for expiry, warnings, and overdue checks is the current calendar date in `America/Chicago`.
- Audit instants are stored in UTC and shown in `America/Chicago`.

## Consequences

### Positive
- A ship date of `2026-03-08` stays `2026-03-08` across the spring-forward transition.
### Negative / tradeoffs
- The product is a single warehouse. Multi-zone sites would need another decision.

## Alternatives considered

- Store every date as UTC midnight. Rejected because DST would shift the displayed day.
- Use the browser timezone. Rejected because two Workers could disagree about "today".

## Related artifacts

- [quality-attributes.md](../nfr/quality-attributes.md)
- Feature specs, Edge Cases
