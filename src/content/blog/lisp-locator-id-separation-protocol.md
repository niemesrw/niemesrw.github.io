---
title: 'LISP: Locator/ID Separation Protocol Available on IOS'
description: 'Overview of the LISP protocol that separates endpoint identifiers from routing locators'
pubDate: 'Mar 21 2010'
---

Cisco IOS release 15.1(1)XB introduced LISP functionality. This protocol addresses a fundamental networking challenge by separating two distinct functions embedded within IP addresses: the Endpoint Identifier (EID) and the Routing Locator (RLOC).

## The Problem

Traditional IPv4 conflates identity with location. The IP address not only indicates the specific host, but also indicates how to locate the host on an IP network. This design creates three primary challenges:

**Mobility:** Host movement between network branches renders addresses unreachable if the address doesn't change.

**Scalability:** Networks must choose between topology-matching addressing or address-matching topology, creating state management difficulties that slow convergence.

**Multihoming:** Hosts across multiple segments require separate EIDs for each connection point.

## The DNS Parallel

Think of DNS, which decoupled human-readable names from numeric addresses - making 74.125.53.121 accessible as a memorable domain name instead.

## LISP Solution

LISP decouples EIDs from RLOCs through intermediate devices performing mapping and encapsulation, requiring no end-device modifications. Existing implementations handle gateway router functions effectively.

I recommend "Patterns In Network Architecture" by Jon Day for deeper context on IP's architectural challenges.
