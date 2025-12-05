---
title: 'CCDE Topic: L2TPv3 & ATOM'
description: 'Technical overview of L2TPv3 and Any Transport over MPLS'
pubDate: 'May 29 2008'
---

This post covers L2TPv3 (Layer 2 Tunneling Protocol version 3) and ATOM (Any Transport over MPLS).

## L2TPv3 Fundamentals

- Layer 2 tunneling protocol (unlike GRE, which supports Layer 3)
- Uses IP protocol type 115
- Does not require MPLS
- Supports encapsulation changes between Customer Edge routers
- Implements security cookies to prevent spoofing
- Separates data and control planes

## ATOM Specifics

ATOM operates as L2TPv3 running over MPLS infrastructure, enabling interworking between different layer 2 technologies.

## Technical Implementation Details

- **Fragmentation:** Pre-tunnel fragmentation prevents remote PE reassembly issues (introduced in IOS 12.0(24)S)
- **QoS Support:** Operates under MQC with CoS/VLAN classification
- **Interworking:** Supports Ethernet-to-IP and Frame Relay-to-Ethernet bridging scenarios

## Debugging Tools

Recommended commands:
- `show mpls l2transport vc`
- `debug mpls l2transport signaling message`
