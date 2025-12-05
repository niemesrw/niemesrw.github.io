---
title: 'NMS Topic: NetFlow'
description: 'Understanding NetFlow for traffic engineering, security analysis, and billing'
pubDate: 'Sep 19 2008'
---

NetFlow is an evolved routing technique that has become a valuable accounting technology for network management. It enables traffic engineering, security analysis, and billing at minimal cost since it comes free on Cisco devices.

## Key Components

NetFlow consists of three parts:

1. Network traffic analysis and collection on network elements
2. Flow record export to a collector device
3. Flow analysis via automated systems or NMS consoles

Flow records capture important data including source/destination IP address, protocol and port, and ToS values.

## Versions

- **Version 5** - Widely deployed
- **Version 8** - Catalyst 6500-specific
- **Version 9** - Recommended for new deployments; the IETF IPFIX working group based its standard on this architecture

## Capabilities vs. Limitations

NetFlow works well for understanding communication patterns and costs but isn't a protocol analyzer replacement. Since NetFlow Data Export (NDE) rides UDP, it faces similar reliability challenges as other UDP applications.

## Design Considerations

- **Engine placement:** Configure NetFlow on ingress/egress interfaces; avoid transit devices
- **Collector placement:** Position collectors near sources; consider Anycast with out-of-band backhaul
