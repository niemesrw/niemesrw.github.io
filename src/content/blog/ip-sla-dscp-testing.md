---
title: 'IP SLA & DSCP Testing'
description: 'Configuring IP SLA probes to measure network performance with DSCP markings'
pubDate: 'Nov 26 2008'
---

This post describes configuring IP SLA (Service Level Agreement) probes to measure network performance, specifically testing both standard and priority traffic marked with DSCP values.

## The Requirement

I needed to implement ICMP-echo probes that would measure delay and loss, and wanted to test priority traffic by configuring probes with DSCP=EF (Expedited Forwarding) markings.

A notable finding: DSCP values are copied in the reply packets from Cisco routers without requiring an IP SLA responder.

## Configuration Example

**Probe 1** - Standard ICMP echo monitoring:
```
ip sla 1
 icmp-echo 172.16.0.4 source-ip 172.16.0.2
 frequency 5
 history buckets-kept 60
```

**Probe 2** - Priority traffic with DSCP=EF:
```
ip sla 2
 icmp-echo 172.16.0.4 source-ip 172.16.0.2
 tos 184
 frequency 5
 history buckets-kept 60
```

Schedule both probes:
```
ip sla group schedule 1 1-2 schedule-period 5 start-time now
```

Verify the configuration by capturing packets to confirm DSCP markings are correctly applied.
