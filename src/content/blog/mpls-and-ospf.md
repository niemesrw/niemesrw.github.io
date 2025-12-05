---
title: 'MPLS and OSPF'
description: 'Initial experiences learning MPLS and OSPF configuration challenges'
pubDate: 'Apr 16 2008'
---

I've been learning about MPLS and completing an MPLS OSPF setup configuration. It's a bit more complicated than it's worth sometimes.

## Key Technical Challenge

By default, links within the same OSPF area are advertised as Type 3 Summary LSAs. To address this issue, you'll want to implement a sham-link configuration.

## Study Guidance

Be familiar with:
- Originating default routes from one CE (Customer Edge) router
- Recognizing these routes as Type 5 LSAs in other areas
- There are a few tricks to get this working correctly
