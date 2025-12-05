---
title: 'Content Networking & Satellite Communication'
description: 'Challenges of designing content networking systems for high-latency satellite communications'
pubDate: 'Dec 13 2008'
---

This post discusses the challenges of designing content networking systems for satellite communications with high latency (approximately 700ms round-trip time). I encountered issues with Cisco's NME-WAE (Network Appliance) caching device on TDMA and FDMA satellite networks.

## The Problem

The WAE's default error-handling behavior creates bypass rules when servers return errors. While this prevents bad data caching, it also blocks cached content, severely degrading user experience on latent networks where the impact of network delays is already significant.

## The Solution

Configure specific error-handling commands:

```
error-handling send-cache-error
error-handling reset-connection
```

These options allow administrators to either send error messages directly to users or reset connections, avoiding full site bypasses.

## Monitoring

Use `show bypass summary` to monitor which sites are being bypassed and why.

## Broader Implications

Traditional network design principles don't account for long-fat networks (LFN). As satellite communications become more prevalent, designers must deliberately consider latency impacts rather than assuming low-latency network assumptions.
