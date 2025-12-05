---
title: 'RIPv2 Advantages & Disadvantages'
description: 'Practical applications and limitations of RIPv2 routing protocol'
pubDate: 'Jun 13 2009'
---

Let's discuss the practical applications and limitations of RIPv2 (Routing Information Protocol version 2).

## Advantages

- Standardized protocol
- VLSM (Variable Length Subnet Mask) compliant
- Provides fast convergence and sends triggered updates when the network changes
- Suitable for snapshot routing on dial-up networks

## Disadvantages

- Maximum hop count of 15 due to count-to-infinity vulnerabilities
- Lacks neighbor awareness
- Multicasts routing table to all neighbors every 30 seconds (except triggered updates)

## Real-World Application

RIPv2 receives unfair criticism but remains useful for specific network topologies. I've seen it effectively solve customer network problems involving Linkway TDMA satellite modems. The protocol's simplicity and minimal configuration overhead made it superior to alternatives like OSPF or BGP for that particular application, especially for operator training purposes.
