---
title: 'CCO Documentation?'
description: 'How CCDE preparation differs from CCIE - focusing on timeless design skills'
pubDate: 'Jul 06 2008'
---

CCDE preparation differs fundamentally from CCIE study. While the CCIE tests CLI skills or Cisco feature implementation skills, the CCDE emphasizes timeless network design skills that transcend vendor-specific knowledge.

## Route Aggregation

Aggregation serves multiple functions:
- Enables network scaling
- Reduces the impact of link failures in specific network areas
- Obscures topology information

However, there's an important counterpoint: Route aggregation hides topology. Route aggregation can result in suboptimal routing.

## Critical Design Considerations

Often-overlooked problems with aggregation include issues with Traffic Engineering and user mobility. Designers should understand when topology hiding becomes problematic and how to address routing inefficiencies.

## Protocol Differences

Link-state and distance-vector routing protocols handle aggregation differently, making protocol selection a fundamental design decision rather than a platform-specific implementation detail.

Understanding foundational networking concepts matters more than memorizing product documentation for design-level certifications.
