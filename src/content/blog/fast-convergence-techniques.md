---
title: 'Fast Convergence Techniques'
description: 'Network design principles and fast convergence techniques for routing protocols'
pubDate: 'May 14 2008'
---

Network design principles and fast convergence techniques for routing protocols.

## Layer 3 vs Layer 2 Core Design

Cisco recommends a routed network core in all cases. Three advantages:

1. **Troubleshooting** - Layer 3 networks offer more diagnostic tools than Layer 2's limited CAM tables and spanning-tree outputs
2. **Deterministic Traffic** - Layer 3 eliminates reliance on spanning-tree algorithms for path selection
3. **Traffic Engineering** - Easier implementation compared to Layer 2's complex VLAN-based approaches

## Fast Convergence Techniques

### Layer 2 Detection
Point-to-point fiber connections with debounce and carrier-delay configurations; IP event dampening on interfaces

### Fast Hello Timers
OSPF and EIGRP timer configurations for rapid failure detection

### SPF Optimization
Throttle tuning with recommended values:
- SPF: 10 100 500
- LSA: 10 100 5000

### Recursion Impact
SPF calculation performance degrades with router count, not link/route quantity.

Note: The CCDE exam heavily emphasizes EIGRP, which may contrast with typical OSPF/BGP background preparation.
