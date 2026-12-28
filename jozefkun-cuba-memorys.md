# Security Vulnerability Disclosure — jozefkun/cuba-memorys

> **Note**: The upstream repository `jozefkun/cuba-memorys` has been archived (read-only) by its owner, so this finding cannot be reported as a repository issue. This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
Cuba Memorys SSRF

**Vulnerability class**
CWE-918

**Affected component**
SSRF sink

**Root cause**
Cuba Memorys allows server-side request forgery to arbitrary URLs.

**Steps to reproduce**
1. Start the server and connect any MCP client.
2. Invoke the affected tool with an internal-network URL in the vulnerable parameter, e.g.:
   {"url": "http://169.254.169.254/latest/meta-data/"}
   (cloud metadata; alternatively http://127.0.0.1:<internal-port>/ or an RFC1918 address)
3. The request is issued server-side at SSRF sink with no scheme/host allow-list; the internal response (or its side effects) is observable.

**Impact**
Server-side requests to arbitrary internal destinations: cloud metadata credential theft, internal service probing and data exposure.

**Reference**
https://github.com/jozefkun/cuba-memorys


**Notes**
This report is part of a coordinated vulnerability disclosure covering the MCP server ecosystem. The same finding has been submitted to MITRE CNA-LR for CVE ID assignment (a public reference is required), so this issue also serves as the public disclosure record.

Discoverer: petuniayan (independent security research)
