# Security Vulnerability Disclosure — multi-service-mcp-server

> **Note**: This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
multi-service-mcp-server path traversal arbitrary file access

**Vulnerability class**
CWE-22

**Affected component**
mcp-server-code.py:735

**Root cause**
Caller-controlled input reaches the dangerous operation at mcp-server-code.py:735.

**Steps to reproduce**
1. Start the server (default transport) and connect any MCP client.
2. Invoke the affected tool with a traversal payload in the vulnerable parameter, e.g.:
   {"path": "../../../../../../etc/passwd"}
   (on Windows targets use "..\\..\\..\\windows\\win.ini"; for write-capable sinks use "../../tmp/poc.txt" with arbitrary content)
3. The path reaches the file operation at mcp-server-code.py:735 with no normalization or allow-root check — the targeted file is read/written outside the intended directory.

**Impact**
Read/overwrite arbitrary files on the host with the server process privileges; write access can be leveraged to plant SSH keys or overwrite configuration for full compromise.

**Reference**
https://gothub.projectsegfau.lt/AdamPippert/multi-service-mcp-server
