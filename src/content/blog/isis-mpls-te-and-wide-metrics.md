---
title: 'IS-IS, MPLS-TE, and Wide Metrics'
description: 'Migrating from narrow to wide metrics for MPLS Traffic Engineering support'
pubDate: 'Feb 17 2009'
---

I've been reading *Traffic Engineering with MPLS* and wanted to discuss the migration from narrow to wide metrics in network routing protocols.

## Why Wide Metrics?

Wide metrics are necessary for MPLS Traffic Engineering support. Networks currently using narrow metrics (the default configuration) must migrate to the wider format. Some legacy devices may only support narrow metrics, potentially requiring workarounds such as excluding them from TE tunnel paths rather than immediate replacement.

## Two Migration Approaches

### Two-Step Process
All routers simultaneously advertise and accept both metric styles, roughly doubling Link State Database (LSDB) size.

### Three-Step Process
Takes longer but avoids the memory constraints of the two-step approach.

Cisco documentation titled "Transitioning IS-IS to a New Technology" (page 465 of the traffic engineering book) is a great resource for network administrators planning this migration.
