---
title: 'CCDE Written Outline Topic 5: Security'
description: 'Breaking down the CCDE security topic into five major areas'
pubDate: 'Apr 01 2008'
---

Here's a breakdown of CCDE Topic 5 on network security, organized into five major areas.

## Security Availability Design Impact

Out-of-band (OOB) device access, control/data plane decoupling, and Paul Baran's distributed networking model for reliability. Compartmentalization ensures that a single vulnerability cannot compromise security entirely, combined with defense in depth strategies.

## Monitoring & Correlation Tools

- SNMP (SNMPv3 recommended)
- NetFlow (port 9996/UDP) for security event analysis
- Syslog and RMON for application monitoring
- DNS for IP resolution in logs
- Radius/AAA for authentication auditing
- NBAR for application classification

## Control Plane Security

Infrastructure address hiding using RFC1918 addresses, MD5 adjacency protection, Generic TTL Security Mechanism (RFC3682), route filtering, and topology hiding techniques.

## Data Plane Protection

Control Plane Policing (COPP), QoS policy enforcement, and BCP38 anti-spoofing measures.

## Incident Response Strategies

- IDS/IPS tools for identification
- IP traceback mechanisms
- Remotely-Triggered Black Holes (RTBH)
- Sink holes for traffic diversion
- Reactive ACL deployment

Bruce Schneier's *Beyond Fear* provides excellent context on system resilience and brittleness in network design.
