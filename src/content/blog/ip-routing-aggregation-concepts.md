---
title: 'IP Routing: Aggregation Concepts and Techniques'
description: 'Combining multiple network prefixes into fewer, larger advertisements'
pubDate: 'May 04 2008'
---

Route aggregation combines multiple network prefixes into fewer, larger advertisements to enhance routing efficiency.

## Key Purposes

- Reduces routing table sizes
- Conceals internal network structure details
- Accelerates convergence during network changes

## Implementation by Protocol

### BGP

Uses `aggregate-address <NET> <MASK> <summary-only>`. At least one more-specific route must exist in the IGP. Creating a null route can establish the necessary IGP entry.

### OSPF

Employs stub areas and `area <Area #> range <NET> <MASK>`. Best practice involves configuring a null route to prevent loops, and reviewing the `no rfc1583 compatible` setting.

### EIGRP

Implements `ip summary-address eigrp <AS> <NET> <MASK>` interface command, which automatically generates a null route. The protocol supports automatic summarization; use `no auto-summary` to disable.

## References

- Cisco OSPF Design Guide
- Cisco EIGRP Design Guide
- Cisco BGP Case Studies
