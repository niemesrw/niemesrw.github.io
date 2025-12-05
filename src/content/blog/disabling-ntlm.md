---
title: 'Disabling NTLM'
description: 'A strategic approach for transitioning from NTLM to Kerberos authentication in Active Directory'
pubDate: 'Apr 10 2019'
---

Here's my approach for transitioning from NTLM to Kerberos authentication in Active Directory environments.

## Process Overview

There are four critical phases for successful NTLM deprecation:

1. **Enable auditing** on domain controllers via Group Policy
2. **Reconfigure applications** to utilize Service Principal Names (SPNs)
3. **Whitelist approved NTLM servers** for exceptions
4. **Deploy blocking** policies to restrict NTLM usage

## Implementation Details

### Audit Configuration

Create a GPO targeting domain controllers to capture NTLM activity through the Windows event log:

```
Applications and Services Logs → Microsoft → Windows → NTLM → Operational
```

### Splunk Integration

Monitor NTLM activity with this search:

```
index=msad sourcetype="WinEventLog:Microsoft-Windows-NTLM/Operational"
```

## Key Takeaway

Auditing is the foundational step before making any restrictive changes. This allows you to identify dependencies and potential compatibility issues before enforcing Kerberos-only authentication.
