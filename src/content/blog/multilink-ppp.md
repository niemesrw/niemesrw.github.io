---
title: 'Multilink PPP'
description: 'Using MLPPP to solve network design challenges with multiple T1 links'
pubDate: 'Jun 10 2008'
---

Multilink PPP (MLPPP) solves several network design challenges when managing multiple T1 links between remote and distribution routers.

## Problems Addressed

1. Ensuring fault tolerance across multiple links
2. Achieving network scalability
3. Simplifying configuration management

## Benefits of MLPPP

- **Simplified routing:** Routing will not change as links fail or recover, eliminating complex failover logic
- **Reduced IP overhead:** One subnet serves the multilink interface instead of separate subnets per T1
- **Dynamic bandwidth adjustment:** QoS policies automatically scale bandwidth as links join or leave the bundle
- **Cisco endorsement:** The Cisco SRND on Enterprise QoS recommends this approach when CPU usage stays below 75%

## Configuration Notes

Avoid static bandwidth statements on multilink interfaces, as they won't accurately reflect dynamic link changes.

In my testing, priority queue bandwidth automatically decreased from 614 kbps to 307 kbps when a T1 disconnected - exactly the behavior we want.
