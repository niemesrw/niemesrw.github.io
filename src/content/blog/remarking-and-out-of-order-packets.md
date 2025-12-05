---
title: 'What is the Issue with Re-marking and OoO Packets?'
description: 'How re-marking packets with out-of-order delivery creates TCP performance problems'
pubDate: 'Aug 30 2009'
---

Let's explore how re-marking packets in conjunction with out-of-order (OoO) delivery creates performance problems for TCP flows.

## The Core Problem

According to RFC 3819 (BCP89), when packets are re-marked by service providers and subsequently delayed through shaping mechanisms, they may arrive out-of-order. This triggers TCP's fast retransmit algorithm unnecessarily, causing the sender to reduce its congestion window and slow transmission rates.

## The Scenario

Consider a practical example: a service provider offers a 10 Mbps subrate Ethernet connection. When FTP traffic exceeds this committed rate, packets get re-marked to a lower class of service. These re-marked packets experience delays in the core network while higher-priority packets pass through, resulting in reordered segment delivery.

## TCP's Response

TCP interprets out-of-order segments as packet loss and invokes fast retransmit, halving TCP's sending rate unnecessarily.

## Design Recommendations

- Configure outbound shaping to match the service provider's subrate
- Use traffic engineering to minimize packet path variations
- Leverage CEF (Cisco Express Forwarding) hashing to ensure consistent routing within your network

While internal networks can reduce reordering through engineering, controlling provider-side behavior remains challenging.
