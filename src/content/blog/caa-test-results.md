---
title: 'CAA Test Results'
description: 'Testing Certification Authority Authorization records with various certificate authorities'
pubDate: 'Dec 29 2018'
---

I configured CAA (Certification Authority Authorization) records to prevent certificate issuance and tested responses from two major providers.

## Test Results

### Amazon Certificate Manager (ACM)

The service blocked certificate issuance but did not send an email notification despite CAA configuration including an IODEF report mechanism.

### Let's Encrypt

The service successfully prevented certificate issuance with error message:

```
CAA record for niem.es prevents issuance.
```

However, no notification email was received.

## Conclusion

If you own a domain, you should certainly configure CAA. It appears to work and is another preventive control against phishing and unauthorized certificate issuance.
