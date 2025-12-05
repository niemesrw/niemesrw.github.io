---
title: 'Network Topology Abstraction & Layering'
description: 'How abstraction can hide critical information in network design'
pubDate: 'May 06 2008'
---

Abstraction in computer science, while useful for understanding complex systems, can inadvertently hide critical information. Abstraction permits our tiny minds to more clearly see the big picture, but this approach has drawbacks.

Reducing problems to abstract representations means you lose information - you effectively "hide" information that might be critical to ensuring scalability. Proper abstraction requires deep protocol knowledge.

## A Challenge

Consider Anycast addresses: when a packet destined for IP address 10.0.0.1 reaches router R2 (originating from a host), what happens next?

The answer depends entirely on the protocol configurations and their interactions - something that gets hidden when we abstract away the details.
