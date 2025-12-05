---
title: 'Fast Convergence Techniques: IS-IS'
description: 'Configuration recommendations for rapid convergence with IS-IS routing protocol'
pubDate: 'Jun 23 2008'
---

IS-IS is a link-state routing protocol comparable to OSPF, well-suited for network designs requiring rapid convergence. IS-IS employs TLVs (Type-Length-Value fields), enabling straightforward protocol extensions, and represents one of two primary choices for Traffic Engineering on MPLS networks.

## Key Optimization Techniques

Eleven configuration recommendations for IS-IS fast convergence:

1. Raise LSP refresh timers
2. Increase MAX LSP lifetime values
3. Adjust PRC intervals
4. Fine-tune SPF intervals
5. Modify LSP generation intervals
6. Implement BFD rather than fast hellos on shared-media networks
7. Calibrate ISIS retransmit intervals
8. Enable overload-bit during initialization
9. Turn off hello padding
10. Prefer single IS type configuration
11. Deploy metric-style wide format

## Additional Recommendations

- Apply ISIS mesh-group settings
- Configure point-to-point interface types on multiaccess segments that function as point-to-point links
