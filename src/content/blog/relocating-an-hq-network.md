---
title: 'Relocating an HQ Network'
description: 'Technical challenges encountered when relocating headquarters infrastructure'
pubDate: 'Aug 07 2012'
---

I wanted to document a few of the hurdles we encountered when relocating our headquarters from existing buildings to a new campus. We redesigned infrastructure with fresh cabling while implementing a routed access model for network switching.

## Network Architecture

We deployed a VLAN strategy with four distinct segments:
- Data VLAN
- Voice VLAN
- Building Management / Security infrastructure VLAN
- Audio / Video VLAN

The conference rooms required separate segmentation due to their complexity, with some spaces supporting up to 30 networked devices.

## Structured Cabling Lessons

While reusing existing cables seemed efficient, practical usage didn't justify the infrastructure costs. We preferred deploying a single 48-port switch per patch panel with minimal patch cables, but the extensive new cabling created a bit of a mess in the wiring closet.

## Server Migration Strategy

We provisioned a Layer 2 circuit to bridge server segments without requiring IP reconfiguration. However, the circuit had unexpected MAC address limitations.

Our solution involved deploying two Cisco 6509 switches with L2TPv3 tunneling, though MTU configuration required careful troubleshooting before achieving proper functionality.
