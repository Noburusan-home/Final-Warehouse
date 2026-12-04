# C4 Level 1 — System context

Workers and Managers use one warehouse application. Unsigned visitors are not a user of operational data.

```mermaid
C4Context
title System Context — Warehouse Operations

Person(worker, "Worker", "Creates and edits open warehouse documents.")
Person(manager, "Manager", "Worker rights plus dispositions, adjustments, and minimums.")
System(wh, "Warehouse Operations", "Shared records for one warehouse.")
SystemDb_Ext(mysql, "MySQL", "System of record, including audit_events.")

Rel(worker, wh, "Uses while signed in", "HTTPS")
Rel(manager, wh, "Uses while signed in", "HTTPS")
Rel(wh, mysql, "Reads and writes", "SQL")
```

## Notes

- No arrow exists for an anonymous reader.
- Timezone for business dates is `America/Chicago` ([ADR-0010](../adr/0010-warehouse-timezone.md)).
