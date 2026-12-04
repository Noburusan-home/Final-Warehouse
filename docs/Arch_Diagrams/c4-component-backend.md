# C4 Level 3 — API components

```mermaid
C4Component
title Components — Express API

Container_Boundary(api, "Express API") {
  Component(auth, "Auth middleware", "JWT", "401 when unsigned. Attaches req.user.id and role.")
  Component(authz, "Role check", "Worker or Manager", "403 when a Worker calls a Manager action.")
  Component(orders, "Orders and shipments", "Feature 1", "Create, edit, cancel, deliver.")
  Component(floor, "Floor documents", "Features 2, 4, 7, 8", "Damage, picks, returns, receipts.")
  Component(stock, "Inventory", "Features 5, 6, 9, 10", "Counts, alerts, lots, locations.")
  Component(equip, "Equipment", "Feature 3", "Devices and issue reports.")
  Component(paging, "Pagination", "ADR-0013", "page and pageSize on every list.")
  Component(version, "Version check", "ADR-0011", "409 on stale version. Idempotent cancel.")
  Component(audit, "Audit writer", "ADR-0012", "One audit_events row per successful command.")
}

Rel(auth, authz, "Passes signed-in user")
Rel(authz, orders, "Allows")
Rel(authz, floor, "Allows")
Rel(authz, stock, "Allows")
Rel(authz, equip, "Allows")
Rel(orders, version, "Checks version")
Rel(floor, version, "Checks version")
Rel(stock, version, "Checks version")
Rel(orders, audit, "Records")
Rel(floor, audit, "Records")
Rel(stock, audit, "Records")
Rel(equip, audit, "Records")
Rel(orders, paging, "Lists")
```
