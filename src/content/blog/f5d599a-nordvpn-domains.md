---
title: 'f5d599a39d02caef1984e95fdc606f838893ffc5.xyz'
description: 'Investigating suspicious hash-based domains receiving NordVPN client traffic'
pubDate: 'Mar 19 2019'
---

I purchased three domains with hash-like names after observing them flagged by OpenDNS/Umbrella as command-and-control traffic destinations. Despite not being registered at the time, I acquired them to monitor incoming connections.

## Setting Up the Honeypot

I set up an Apache server with a Let's Encrypt certificate and started logging traffic.

## Key Findings

The logs showed substantial traffic from NordVPN clients attempting API calls:

```
"POST /v1/users/tokens/renew HTTP/1.1" 404 219 "-" "NordApp android (playstore/3.11.3) Android 9"
```

Devices running NordVPN versions 3.11.2 and 3.11.3 were making requests to endpoints like:
- `/v1/servers/count`
- `/v1/users/tokens/renew`

This generated significant AWS bandwidth consumption visible in my utilization charts.

## Investigation

I attempted sandboxing the NordVPN 3.11.3 application without reproducing the issue and contacted NordVPN security for investigation. I'm still uncertain whether misconfiguration or another factor caused this behavior.

## Community Response

Two commenters confirmed similar observations on their networks, suggesting this was a widespread issue affecting multiple organizations monitoring these specific domains.
