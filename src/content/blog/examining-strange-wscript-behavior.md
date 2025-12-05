---
title: 'Examining strange wscript behavior'
description: 'Security analysis of suspicious Windows Script Host activity, including hex decoding of command-line parameters and VirusTotal examination'
pubDate: 'Apr 28 2019'
---

I recently came across some suspicious Windows Script Host activity that was blocked by Cylance's script control. The attack involved executing an obfuscated JavaScript file through wscript.exe, and I wanted to dig deeper to understand what was happening.

## The Initial Command

The blocked command looked something like this:

```
wscript.exe "C:\ProgramData\{GUID}\domo.txt" [encoded URL] "//B" "//E:jscript" "--IsErIk"
```

Some key things stood out to me:

- The `/E:jscript` flag tells Windows to interpret the file as JScript regardless of the extension
- The `/B` flag runs the script noninteractively (batch mode)
- The encoded parameter decoded to a CloudFront URL
- The `--IsErIk` argument appeared to trigger anti-sandbox checks

## Obfuscation Techniques

The script employed multiple evasion layers that made analysis challenging:

1. **Comment wrapping** - JavaScript code was wrapped in `/* */` comments with binary data interspersed
2. **Hex encoding** - Payloads were encoded as hex strings requiring decoding
3. **Dynamic evaluation** - Code was reconstructed at runtime using `String.fromCharCode()` and `new Function()`
4. **Argument validation** - The script verified specific command-line arguments were present before executing

## Analysis Methodology

To analyze this malware, I progressively:

1. Stripped the comment blocks to reveal the underlying code
2. Decoded hex strings using Node.js
3. Created callgraph visualizations to map function relationships
4. Renamed obfuscated functions for clarity

## Classification

After the analysis, the malware was identified as **APA (Advanced Persistent Adware)**, consistent with prior research from Booz Allen Hamilton documenting similar techniques.

At this point, I was satisfied that it was malicious and moved on to creating IOCs for detection via GRR and Splunk.
