---
title: 'Abstraction, Layering, and a Little Anycast'
description: 'Examining BGP and IGP interaction when learning the same prefix from multiple protocols'
pubDate: 'May 08 2008'
---

This post examines BGP and IGP (OSPF) interaction when a router learns about the same prefix through multiple protocols.

## The Core Problem

When R2 learns about prefix 10.0.0.1/32 through both OSPF (AD 110) and eBGP (AD 20), administrative distance initially suggests eBGP should win. However, the outcome changes based on BGP configuration.

## Configuration Impact

- **With a BGP `network` statement:** OSPF path is preferred
- **Without the `network` statement:** eBGP path is selected

## Alternative Approach

Using the `network backdoor` command allows routers to prefer IGP routes over eBGP while preventing advertisement to eBGP peers - resulting in a RIB-failure status.

## Conclusion

When designing networks, you must have deep knowledge of how protocols operate and interact with other protocols. This example illustrates why understanding protocol mechanics remains essential for network architects.
