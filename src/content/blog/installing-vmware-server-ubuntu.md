---
title: 'Installing VMWARE Server 1.0.5 on Ubuntu 8.04 - 64 bit edition'
description: 'Step-by-step guide for VMware Server installation on Ubuntu'
pubDate: 'May 17 2008'
---

Here are installation instructions for VMware Server 1.0.5 on Ubuntu 8.04 64-bit systems.

## Prerequisites

Install required packages via apt-get:
```bash
apt-get install build-essential ia32-libs xinetd kernel-package
```

## SSL Certificate Setup

Create empty SSL certificate files:
```bash
touch /etc/vmware/ssl/rui.key
touch /etc/vmware/ssl/rui.crt
```

## Patch Installation

Download the vmware-any-any update patch, extract it, and run:
```bash
./runme.pl
```

## Library Dependencies

Copy specific system libraries to VMware's lib directory to resolve compatibility issues with `libgcc_s.so.1` and `libpng12.so.0`.
