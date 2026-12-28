# Security Vulnerability Disclosure — GongRzhe/Gmail-MCP-Server

> **Note**: The upstream repository `GongRzhe/Gmail-MCP-Server` has been archived (read-only) by its owner, so this finding cannot be reported as a repository issue. This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
Gmail-MCP-Server attachment savePath arbitrary file write

**Vulnerability class**
CWE-22

**Affected component**
src/index.ts:1164-1165
Sink code: `fs.writeFileSync(fullPath, buffer);`

**Root cause**
A caller-controlled tool/request parameter reaches a filesystem operation at src/index.ts:1164-1165 without normalization, canonicalization, or allow-root confinement. An attacker supplies a path containing traversal sequences (e.g. ../../../../etc/passwd) or an absolute path, which the sink resolves outside the intended base directory.

**Steps to reproduce**
1. Start the server (default transport) and connect any MCP client.
2. Invoke the affected tool with a traversal payload in the vulnerable parameter, e.g.:
   {"path": "../../../../../../etc/passwd"}
   (on Windows targets use "..\\..\\..\\windows\\win.ini"; for write-capable sinks use "../../tmp/poc.txt" with arbitrary content)
3. The path reaches the file operation at src/index.ts:1164-1165 with no normalization or allow-root check — the targeted file is read/written outside the intended directory.

**Impact**
Read/overwrite arbitrary files on the host with the server process privileges; write access can be leveraged to plant SSH keys or overwrite configuration for full compromise.

**Reference**
https://github.com/GongRzhe/Gmail-MCP-Server/blob/main/src/index.ts#L1164


**Notes**
This report is part of a coordinated vulnerability disclosure covering the MCP server ecosystem. The same finding has been submitted to MITRE CNA-LR for CVE ID assignment (a public reference is required), so this issue also serves as the public disclosure record.

Discoverer: petuniayan (independent security research)
