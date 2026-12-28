# Security Vulnerability Disclosure — synaplan

> **Note**: This document serves as the public disclosure record for coordinated vulnerability disclosure and CVE ID assignment via MITRE CNA-LR.
>
> Discoverer: petuniayan — 2026-12-28

---

**Summary**
Synaplan default credentials — Default administrative credentials

**Vulnerability class**
CWE-1391

**Affected component**
frontend/src/constants/firstRunAdmin.ts:3

**Root cause**
Ships a default admin credential (firstRunAdmin.ts:3); deployments that do not rotate are remotely accessible.
The application ships a default administrative credential at frontend/src/constants/firstRunAdmin.ts:3; deployments that do not rotate it are remotely accessible with the well-known default.

**Steps to reproduce**
1. Deploy with default configuration.
2. Authenticate with the shipped default credentials — access is granted without any forced rotation.

**Impact**
Default credentials grant administrative access to deployments that did not rotate them.

**Reference**
https://github.com/metadist/synaplan/blob/main/frontend/src/constants/firstRunAdmin.ts#L3
