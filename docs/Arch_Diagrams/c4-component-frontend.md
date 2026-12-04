# C4 Level 3 — SPA components

```mermaid
C4Component
title Components — Vue SPA

Container_Boundary(spa, "Vue SPA") {
  Component(guard, "Route guard", "Vue Router", "Sends unsigned users to Sign in. No public operational route.")
  Component(lists, "Paged tables", "Vuetify", "One page. Next page requests page+1.")
  Component(orders, "Supplier orders", "Feature 1", "Supplier orders and outbound shipments.")
  Component(receive, "Receipts", "Feature 8", "Receiving and inspection.")
  Component(picks, "Pick lists", "Feature 4", "Verify pick and pack.")
  Component(stock, "Inventory balance", "Features 5, 6, 9, 10", "Counts, stock alerts, lots, locations.")
  Component(except, "Exceptions", "Features 2, 7", "Damage reports and returns.")
  Component(equip, "Equipment", "Feature 3", "Devices.")
}

Rel(guard, lists, "After sign-in")
Rel(lists, orders, "Renders")
Rel(lists, receive, "Renders")
Rel(lists, picks, "Renders")
Rel(lists, stock, "Renders")
Rel(lists, except, "Renders")
Rel(lists, equip, "Renders")
```

Screen headings match the feature Screen Requirements. The words "schedule page", "game row", and "status badge" are not used.
