# Security Vulnerability Disclosure — gongrzhe/office-word-mcp-server

> **Note**: The upstream repository `gongrzhe/office-word-mcp-server` has been archived (read-only) by its owner, so this finding cannot be reported as a repository issue. This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
Office Word MCP Server filename/output_filename arbitrary file read and write

**Vulnerability class**
CWE-22

**Affected component**
main.py:161 -> document_utils.py:187 (chain)
Sink code: `zipfile.ZipFile(filename) read + write chain`

**Root cause**
Tool params filename/output_filename registered at main.py:161 reach document_utils.py:187 zipfile.ZipFile read, file_utils.py:37 open("a"), extended_document_tools.py:144 shutil.move with no normalization or allow-root check. Read+write both confirmed (series A case 11).

**Steps to reproduce**
1. Start the server (default transport) and connect any MCP client.
2. Invoke the affected tool with a traversal payload in the vulnerable parameter, e.g.:
   {"path": "../../../../../../etc/passwd"}
   (on Windows targets use "..\\..\\..\\windows\\win.ini"; for write-capable sinks use "../../tmp/poc.txt" with arbitrary content)
3. The path reaches the file operation at main.py:161 -> document_utils.py:187 (chain) with no normalization or allow-root check — the targeted file is read/written outside the intended directory.

**Impact**
Read/overwrite arbitrary files on the host with the server process privileges; write access can be leveraged to plant SSH keys or overwrite configuration for full compromise.

**Reference**
https://github.com/gongrzhe/office-word-mcp-server/blob/main/main.py#L161


**Notes**
This report is part of a coordinated vulnerability disclosure covering the MCP server ecosystem. The same finding has been submitted to MITRE CNA-LR for CVE ID assignment (a public reference is required), so this issue also serves as the public disclosure record.

Discoverer: petuniayan (independent security research)
