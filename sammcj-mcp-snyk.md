# Security Vulnerability Disclosure — sammcj/mcp-snyk

> **Note**: The upstream repository `sammcj/mcp-snyk` has been archived (read-only) by its owner, so this finding cannot be reported as a repository issue. This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
mcp-snyk command injection (issue #776)

**Vulnerability class**
CWE-78

**Affected component**
src/index.ts:97
Sink code: `return execSync(fullCommand, { encoding: 'utf8' });`

**Root cause**
Caller-controlled input reaches the dangerous operation at src/index.ts:97.

**Steps to reproduce**
1. Start the server and connect any MCP client.
2. Invoke the affected tool with a command-injection payload in the vulnerable parameter, e.g.:
   {"input": "; id #"}
3. The injected command executes at src/index.ts:97 with the server process privileges.

**Impact**
Arbitrary OS command execution with the privileges of the MCP server process — full compromise of the host it runs on.

**Reference**
https://github.com/sammcj/mcp-snyk/blob/main/src/index.ts#L97


**Notes**
This report is part of a coordinated vulnerability disclosure covering the MCP server ecosystem. The same finding has been submitted to MITRE CNA-LR for CVE ID assignment (a public reference is required), so this issue also serves as the public disclosure record.

Discoverer: petuniayan (independent security research)
