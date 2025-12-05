---
title: 'Importing Wildfire reports into MISP and TheHive'
description: 'How to convert Palo Alto Networks Wildfire reports into STIX format for import into MISP and TheHive'
pubDate: 'Oct 14 2019'
---

I've been experimenting with TheHive and MISP (an open-source threat intelligence platform) for security incident management, and wanted to document a quick solution I found.

## The Problem

I needed to get Palo Alto Networks Wildfire reports into MISP so they could be published to TheHive for incident response workflows. The challenge was converting the Wildfire report format into something MISP could understand.

## The Solution

The key is using the **pan-stix** package to convert Wildfire reports. After some trial and error, I found two critical steps:

1. **Use the correct command argument**: When running `wildfire-to-stix.py`, use the `-f stix-ol` flag
2. **Select the right import format**: During MISP import, choose **STIX 1.1.1** format

## Result

Following this approach, the converted threat data successfully appeared in TheHive after being published through MISP. This demonstrates successful integration between three key security tools:

- **Wildfire** - threat detection
- **MISP** - threat intelligence sharing
- **TheHive** - incident response platform

It's a simple solution, but hopefully it saves someone else the time I spent figuring it out.
