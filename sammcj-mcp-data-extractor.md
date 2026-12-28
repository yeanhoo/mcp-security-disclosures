# Security Vulnerability Disclosure — sammcj/mcp-data-extractor

> **Note**: The upstream repository `sammcj/mcp-data-extractor` has been archived (read-only) by its owner, so this finding cannot be reported as a repository issue. This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
mcp-data-extractor targetDir arbitrary path write

**Vulnerability class**
CWE-22

**Affected component**
src/index.ts:150-155
Sink code: `await fs.writeFile(filePath, svg.content, 'utf-8');`

**Root cause**
A caller-controlled tool/request parameter reaches a filesystem operation at src/index.ts:150-155 without normalization, canonicalization, or allow-root confinement. An attacker supplies a path containing traversal sequences (e.g. ../../../../etc/passwd) or an absolute path, which the sink resolves outside the intended base directory.

**Steps to reproduce**
1. Start the server (default transport) and connect any MCP client.
2. Invoke the affected tool with a traversal payload in the vulnerable parameter, e.g.:
   {"path": "../../../../../../etc/passwd"}
   (on Windows targets use "..\\..\\..\\windows\\win.ini"; for write-capable sinks use "../../tmp/poc.txt" with arbitrary content)
3. The path reaches the file operation at src/index.ts:150-155 with no normalization or allow-root check — the targeted file is read/written outside the intended directory.

**Impact**
Read/overwrite arbitrary files on the host with the server process privileges; write access can be leveraged to plant SSH keys or overwrite configuration for full compromise.

**Reference**
https://github.com/sammcj/mcp-data-extractor/blob/main/src/index.ts#L150


**Notes**
This report is part of a coordinated vulnerability disclosure covering the MCP server ecosystem. The same finding has been submitted to MITRE CNA-LR for CVE ID assignment (a public reference is required), so this issue also serves as the public disclosure record.

Discoverer: petuniayan (independent security research)
