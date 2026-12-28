# Security Vulnerability Disclosure — mcp-rest-api

> **Note**: This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
mcp-rest-api SSRF via caller-configured request target

**Vulnerability class**
CWE-918

**Affected component**
src/index.ts:419

**Root cause**
A caller-controlled URL reaches an outbound server-side HTTP request at src/index.ts:419 with no scheme allowlist, no host allowlist, and no private/loopback/cloud-metadata IP exclusion, so the server can be driven to reach internal services or cloud metadata (169.254.169.254).

**Steps to reproduce**
1. Start the server and connect any MCP client.
2. Invoke the affected tool with an internal-network URL in the vulnerable parameter, e.g.:
   {"url": "http://169.254.169.254/latest/meta-data/"}
   (cloud metadata; alternatively http://127.0.0.1:<internal-port>/ or an RFC1918 address)
3. The request is issued server-side at src/index.ts:419 with no scheme/host allow-list; the internal response (or its side effects) is observable.

**Impact**
Server-side requests to arbitrary internal destinations: cloud metadata credential theft, internal service probing and data exposure.

**Reference**
https://github.com/dkmaker/mcp-rest-api/blob/main/src/index.ts#L419
