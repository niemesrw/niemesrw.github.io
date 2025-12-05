---
title: 'Update: f5d599a39d02caef1984e95fdc606f838893ffc5.xyz'
description: 'Continued observation of suspicious NordVPN domain activity despite claimed fix'
pubDate: 'Apr 16 2019'
---

Despite NordVPN claiming the issue was resolved in their latest update, I continued observing traffic to suspicious domains as of today.

## Suspicious Domains

The traffic continues to these hash-based domain names across multiple TLDs:

- `dfbfb63dcaff96fbe9616fb806e4799f.com`
- `07bf396c25d9a624281c97752aee0247e4229b84` (.xyz, .com, .info)
- `d234304f57772cf6be78ab6c24a65c91ce896fff` (.xyz, .com, .info)
- `cbb0c7dae8061aca012b8a910062c33f3642e383` (.xyz, .com, .info)

## Community Feedback

The comments on this post raised serious concerns. One user stated that this behavior pattern - probing multiple hash-based domains - is consistent with what a botnet-infected host does when looking for a C&C server.

Another commenter reported collecting 234 firewall rules blocking NordVPN-generated domain requests, with domains registered through NameCheap.

The pattern suggests potential command-and-control infrastructure probing rather than legitimate API testing.
