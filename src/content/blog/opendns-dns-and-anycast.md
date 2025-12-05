---
title: 'OpenDNS, DNS, and Anycast'
description: 'Understanding Anycast and how OpenDNS uses it for DNS services'
pubDate: 'Apr 29 2008'
---

OpenDNS is a public DNS service offering two accessible server addresses:
- 208.67.222.222
- 208.67.220.220

## Traffic Flow Types

1. **Unicast** - peer-to-peer communication (1 to 1) using IP classes A, B, C
2. **Multicast** - one-to-many communication using class D addresses (224.0.0.0 to 239.255.255.255)
3. **Broadcast** - one-to-all communication (255.255.255.255)
4. **Anycast** - 1 to x, where x is the closest (from a routing perspective) Unicast address

## How Anycast Works

Anycast functions well for UDP-based applications like DNS because queries go to the nearest available server. Top-level domain servers use Anycast addressing.

The IP addresses you want to use for Anycast are advertised in several places within your network. Routing automatically directs traffic to the closest advertisement point, with failover to the next-nearest if a route becomes unavailable.

Consider using BGP peering with load balancers for health checking to prevent blackholing traffic when physical servers are unavailable.
