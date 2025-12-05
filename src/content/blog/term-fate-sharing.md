---
title: 'Term: Fate Sharing'
description: 'A fundamental principle in network architecture design'
pubDate: 'Apr 23 2008'
---

Fate sharing is a fundamental principle in network architecture where communicating entities maintain their own state, and if one entity fails, that state is lost with it. If you have a TCP connection open to a web server, and that web server dies, your TCP connection dies with it.

## Two Interpretations

### Datagram Model Perspective

David D. Clark's seminal work defines fate sharing as a design choice favoring resilience through simplicity. Rather than burdening intermediate network infrastructure with maintaining communication state, this model pushes responsibility upward to endpoints. This enables simpler network operations and allows applications to handle failures - a browser can refresh and reconnect to a different server.

### Hardware-Software Coupling

Russ White described it as the coupling of hardware and software states. In practical networking terms, if a physical link or trunk fails, all devices depending exclusively on that path fail simultaneously.

## Design Implications

The tension in modern network design emerges from this philosophy's limitations. While the datagram model simplifies infrastructure, Quality of Service requirements sometimes necessitate network-embedded state (like RSVP), which contradicts fate-sharing principles and complicates management.

Network designers must balance the engineering simplicity of stateless systems against the complexity of introducing state into infrastructure for performance guarantees.
