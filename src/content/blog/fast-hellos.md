---
title: 'Fast Hellos'
description: 'Design considerations for implementing fast hello mechanisms in network infrastructure'
pubDate: 'May 16 2008'
---

When implementing fast hello mechanisms in network infrastructure, there's a key scalability challenge: when routers have numerous interfaces sending subsecond hellos, the Route Processor (RP) must handle substantial hello packet volume.

## Recommended Approaches

### Point-to-Point Interface Design

Using point-to-point connections enables quicker interface failure detection and represents a more scalable solution than frequent hello packets.

### Bidirectional Forwarding Detection (BFD)

As an alternative, BFD offers protocol-independent failure signaling across multiple interface protocols simultaneously.

Check out Cisco documentation on both BFD and OSPF fast hello packet support for more details.
