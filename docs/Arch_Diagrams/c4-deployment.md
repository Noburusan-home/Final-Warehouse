# C4 deployment

```mermaid
C4Deployment
title Deployment — lab

Deployment_Node(pc, "Lab machine", "Windows or similar") {
  Container(browser, "Browser", "Chrome or Edge", "Vue SPA")
  Container(node, "Node process", "Express", "Port 3200, base /warehouse/")
  ContainerDb(mysql, "MySQL", "Local instance", "One warehouse database")
}

Rel(browser, node, "HTTPS or HTTP localhost", "JSON")
Rel(node, mysql, "TCP", "SQL")
```

## Notes

- One process. No load balancer.
- Business dates use the server timezone `America/Chicago`, not the browser zone.
