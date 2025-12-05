---
title: 'Getting to A+ with Qualys'
description: 'Achieving an A+ rating on SSL Labs Server Test'
pubDate: 'Dec 29 2018'
---

I documented my journey achieving an A+ rating on Qualys's SSL Labs Server Test, a tool that evaluates website encryption security between users and servers.

## Initial A Rating (Dec 28, 2018)

First steps to get the A rating:

- Disabled outdated SSL/TLS protocols
- Implemented CAA (DNS Certification Authority Authorization) policy
- Modified Apache config:

```apache
SSLProtocol TLSv1.2
```

## Upgraded to A+ (Dec 29, 2018)

The key to getting from A to A+ was adding HTTP Strict Transport Security (HSTS):

```apache
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
```

## Why This Matters

TLS versions prior to 1.2 contain known vulnerabilities enabling eavesdropping. CAA records allow domain owners to specify which certificate authorities may issue certificates for their domain, reducing unintended certificate issuance risks.

HSTS emerged as the distinguishing factor between A and A+ ratings after comparing peer sites with similar cipher strengths and key exchanges.
