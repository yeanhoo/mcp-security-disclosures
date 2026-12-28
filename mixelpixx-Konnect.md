# Security Vulnerability Disclosure — mixelpixx/Konnect

> **Note**: The upstream repository `mixelpixx/Konnect` has been archived (read-only) by its owner, so this finding cannot be reported as a repository issue. This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
Konnect output parameter arbitrary path write

**Vulnerability class**
CWE-22

**Affected component**
crates/konnect-core/src/tools/sch_export.rs:297
Sink code: `std::fs::write(&output_path, &rendered.png)`

**Root cause**
sch_export.rs:294-297 takes the caller-controlled output path, creates arbitrary parent dirs with create_dir_all, and writes the rendered PNG via std::fs::write — arbitrary file write with auto-mkdir.

**Steps to reproduce**
1. Start the server (default transport) and connect any MCP client.
2. Invoke the affected tool with a traversal payload in the vulnerable parameter, e.g.:
   {"path": "../../../../../../etc/passwd"}
   (on Windows targets use "..\\..\\..\\windows\\win.ini"; for write-capable sinks use "../../tmp/poc.txt" with arbitrary content)
3. The path reaches the file operation at crates/konnect-core/src/tools/sch_export.rs:297 with no normalization or allow-root check — the targeted file is read/written outside the intended directory.

**Impact**
Read/overwrite arbitrary files on the host with the server process privileges; write access can be leveraged to plant SSH keys or overwrite configuration for full compromise.

**Reference**
https://github.com/mixelpixx/Konnect/blob/main/crates/konnect-core/src/tools/sch_export.rs#L297


**Notes**
This report is part of a coordinated vulnerability disclosure covering the MCP server ecosystem. The same finding has been submitted to MITRE CNA-LR for CVE ID assignment (a public reference is required), so this issue also serves as the public disclosure record.

Discoverer: petuniayan (independent security research)
