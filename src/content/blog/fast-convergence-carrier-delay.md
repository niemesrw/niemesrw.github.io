---
title: 'Fast Convergence & Carrier-Delay'
description: 'Configuring carrier delay for optimal network convergence'
pubDate: 'Dec 12 2008'
---

Let's discuss carrier delay configuration in network interfaces, drawn from "Definitive MPLS Network Designs." Carrier delay determines how long a system waits before signaling the control plane when detecting a link failure.

## Default Behavior

The interface typically waits 2 seconds before signaling failure to the control plane.

## Best Practice Considerations

While setting carrier-delay to 0 enables immediate failure signaling, this approach may not suit all scenarios. Account for underlying transport recovery times.

## Practical Examples

- **Protected SDH links** with 80ms recovery times warrant waiting at least that duration before signaling carrier loss
- **Unstable serial links** that frequently drop and recover benefit from delayed signaling to prevent unnecessary control plane disruptions

## Takeaway

Optimal carrier-delay configuration requires balancing rapid failure detection against transport-specific recovery characteristics. A one-size-fits-all approach ignores real-world network conditions where temporary disruptions may resolve independently.
