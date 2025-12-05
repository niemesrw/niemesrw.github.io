---
title: 'Multicast Notes'
description: 'Key multicast design principles for CCDE certification'
pubDate: 'May 15 2008'
---

Key multicast design principles for network engineers:

## Primary Design Recommendations

- Avoid Dense mode; use Sparse mode exclusively
- Hardcode router IDs in IGP when deploying multiple loopbacks with Anycast-RP
- Combine Anycast-RP with AutoRP when feasible
- Replace RP fallback with `no ip pim dm-fallback` command

## Sparse Mode Configuration

Sparse mode requires a Rendezvous Point (RP) for shared tree data. Three RP assignment methods exist:

### AutoRP
Requires candidate RPs and mapping agents using specific commands and ensuring IP reachability through IGP routing.

### BSR (BootStrap Router)
Uses distinct commands for candidate and RP configuration.

### Anycast-RP
Configures identical RP addresses across multiple routers, requiring static RP configuration on all routers. Uses loopback interface setup and MSDP peer connections.

## Key Takeaway

Combining AutoRP with Anycast-RP eliminates per-router RP address configuration overhead.
