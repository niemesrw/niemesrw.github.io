---
title: 'Aggregation and Suboptimal Routing'
description: 'Understanding the trade-offs of route aggregation in network design'
pubDate: 'May 06 2008'
---

When network administrators aggregate IP address blocks for advertisement purposes, they inherently obscure underlying topology details.

## Example

If separate subnets like 10.1.0.0/16 and 10.2.0.0/16 are combined into a single 10.0.0.0/8 aggregate and distributed across multiple links, the broader network loses visibility into the optimal path for traffic.

## The Trade-off

You effectively "hide" topological information and can cause suboptimal routing. This means routers making forwarding decisions lack the granular knowledge needed to select the truly optimal path, potentially causing traffic to traverse suboptimal routes despite better alternatives existing elsewhere in the network.

This represents a trade-off inherent to aggregation - while it reduces routing table size and simplifies network management, it can compromise routing efficiency by limiting path selection visibility across the network infrastructure.
