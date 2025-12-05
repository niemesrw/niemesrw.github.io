---
title: 'NX-OS & ECMP'
description: 'Understanding Equal-Cost MultiPath routing and per-packet load balancing in Cisco networks'
pubDate: 'Mar 29 2010'
---

Let's discuss Equal-Cost MultiPath (ECMP) routing in Cisco networks. By default, per-packet load balancing is disabled - but why?

## Why Per-Packet Load Balancing is Disabled

Per-packet load balancing is generally problematic because it doesn't guarantee that packets will take the same path for a src-dst pair, which could lead to packet reordering. This is particularly problematic for certain applications such as VoIP.

Instead, IOS routers hash specific packet fields to ensure packets in the same flow take consistent paths.

## Key Commands

Different platforms use different commands to determine packet paths:

| Platform | Command |
|----------|---------|
| IOS | `show ip cef exact-route` |
| Catalyst 6500/7600 | `show mls cef exact-route` |
| NX-OS | `show routing hash` |

Ivan Peplenjak has a great article on ECMP fine-tuning that I recommend checking out.
