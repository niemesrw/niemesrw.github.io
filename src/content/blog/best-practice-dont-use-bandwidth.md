---
title: "Best Practice: Don't Use Bandwidth Statement"
description: 'Why you should avoid configuring bandwidth statements on physical router interfaces'
pubDate: 'May 22 2008'
---

Don't configure the bandwidth statement on physical router interfaces. The reasoning is that the routing protocol will throttle updates propagated through this interface based on this setting.

## Exception: Tunnel Interfaces

Tunnel interfaces require special consideration because they have a default bandwidth of 9.6 kbps (or 100 kbps in newer IOS versions), which is typically too low for modern network requirements.

## Additional Considerations

For serial interfaces, actual circuits might be 64 kbps while default bandwidth settings assume 1.544 Mbps - this mismatch can cause problems if you're not careful.

Reference Cisco's IOS Interface Configuration Guide for additional details.
