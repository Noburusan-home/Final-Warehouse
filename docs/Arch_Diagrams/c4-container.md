# C4 Level 2 — Containers

```mermaid
C4Container
title Containers — Warehouse Operations

Person(worker, "Worker", "Signed-in floor role")
Person(manager, "Manager", "Signed-in supervisor role")

Container_Boundary(app, "Warehouse Operations") {
  Container(spa, "Vue SPA", "Vue 3, Vuetify", "Screens named in feature specs. One page of a list at a time.")
  Container(api, "Express API", "Node.js", "Auth, version checks, pagination, audit writes. Base path /warehouse/.")
}

ContainerDb(db, "MySQL", "Relational", "Documents, balances, audit_events")

Rel(worker, spa, "Uses", "HTTPS")
Rel(manager, spa, "Uses", "HTTPS")
Rel(spa, api, "JSON", "Bearer token")
Rel(api, db, "SQL", "Sequelize")
```

## Notes

- The SPA sends `version` on edit and complete.
- The API rejects a missing token before a controller runs.
