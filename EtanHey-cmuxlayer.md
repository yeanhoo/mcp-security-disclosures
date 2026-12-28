# Security Vulnerability Disclosure — EtanHey/cmuxlayer

> **Note**: The upstream repository `EtanHey/cmuxlayer` has been archived (read-only) by its owner, so this finding cannot be reported as a repository issue. This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
cmuxlayer boot_prompt_path arbitrary file read

**Vulnerability class**
CWE-22

**Affected component**
src/delivery/input-policy.ts:387 (policy) + spawn.ts:848 (sink)
Sink code: `getBootPromptPath returns value as-is; spawn.ts:848 readFile(path)`

**Root cause**
input-policy.ts:387 getBootPromptPath() performs only a non-empty check on the tool argument boot_prompt_path; the value reaches spawn.ts:848 readFile with no confinement, and the content is used as the agent boot prompt.

**Steps to reproduce**
1. Start the server (default transport) and connect any MCP client.
2. Invoke the affected tool with a traversal payload in the vulnerable parameter, e.g.:
   {"path": "../../../../../../etc/passwd"}
   (on Windows targets use "..\\..\\..\\windows\\win.ini"; for write-capable sinks use "../../tmp/poc.txt" with arbitrary content)
3. The path reaches the file operation at src/delivery/input-policy.ts:387 (policy) + spawn.ts:848 (sink) with no normalization or allow-root check — the targeted file is read/written outside the intended directory.

**Impact**
Read/overwrite arbitrary files on the host with the server process privileges; write access can be leveraged to plant SSH keys or overwrite configuration for full compromise.

**Reference**
https://github.com/EtanHey/cmuxlayer/blob/main/src/delivery/input-policy.ts#L387


**Notes**
This report is part of a coordinated vulnerability disclosure covering the MCP server ecosystem. The same finding has been submitted to MITRE CNA-LR for CVE ID assignment (a public reference is required), so this issue also serves as the public disclosure record.

Discoverer: petuniayan (independent security research)
