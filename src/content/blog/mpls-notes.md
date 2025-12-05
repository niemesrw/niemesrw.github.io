---
title: 'MPLS Notes'
description: 'Key takeaways from MPLS training and how it benefits service providers'
pubDate: 'Apr 28 2008'
---

Key takeaways from formalized MPLS training, focusing on how this technology benefits service providers.

## Historical Context

MPLS initially provided speed advantages through packet switching using tags instead of Layer 3 addresses. However, this advantage has become obsolete because most lookups are done in hardware.

## Core Benefit

The primary advantage is that MPLS allows providers to keep external routes at the edges of their networks. This elegantly solves a significant scaling problem in large service provider networks.

## The Problem MPLS Solves

Traditional approaches create scaling challenges:

1. **Redistribution approach:** Advertising customer routes into the IGP doesn't scale - providers potentially need to handle hundreds of thousands of routes
2. **Full iBGP mesh approach:** Requires [n×(n-1)]/2 peering relationships, which is impractical at scale

## The MPLS Solution

By running an IGP with MPLS and peering via edge router loopback interfaces, providers achieve elegant separation: MPLS removes the requirement of full mesh, and removes the requirement to redistribute routes into your cloud.

MPLS enables service providers to maintain routing tables exclusively at network edges while transit routers handle only forwarding without managing customer routes or convergence concerns.
