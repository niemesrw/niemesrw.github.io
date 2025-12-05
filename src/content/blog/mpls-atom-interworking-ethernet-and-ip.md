---
title: 'MPLS ATOM Interworking - Ethernet and IP'
description: 'Configuring L2TPv3 interworking capabilities for encapsulation changes across MPLS'
pubDate: 'May 29 2008'
---

This post explains interworking capabilities in L2TPv3, which enables encapsulation changes between Customer Edge (CE) devices across an MPLS cloud.

## Interworking Capabilities

- **Ethernet interworking** supports both IP and non-IP protocols
- **IP interworking** handles IP traffic exclusively

## Configuration Scenarios

### Frame Relay to Ethernet Interworking

Provider Edge (PE) routers translate Frame Relay DLCI traffic into Ethernet frames. PE1 connects to an Ethernet CE device, while PE2 bridges Frame Relay to the MPLS network. The pseudowire class specifies `interworking ethernet` to enable this translation.

### Frame Relay to IP Interworking

This variant uses `interworking ip` in the pseudowire configuration, allowing direct IP connectivity. A key requirement: `ip ospf network broadcast` ensures OSPF compatibility across different physical media types.

## Verification Commands

Key commands for troubleshooting:
- MPLS forwarding tables on both PEs
- L2 transport virtual circuit status
- Binding information showing local and remote labels
- Statistics confirming bidirectional packet flow

Both scenarios achieved successful connectivity with 100% ping success rates between customer sites.
