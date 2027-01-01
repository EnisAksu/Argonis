# Sigma File Manager Mark-of-the-Web (MoTW) Bypass Vulnerability

> GitHub Security Advisory: [GHSA-w929-3rg3-m6g7](https://github.com/aleksey-hoffman/sigma-file-manager/security/advisories/GHSA-w929-3rg3-m6g7) (published by the vendor on 2026-12-29) · CVE: [CVE-2026-163789](https://www.cve.org/CVERecord?id=CVE-2026-163789) · **Fixed in [2.4.0](https://github.com/aleksey-hoffman/sigma-file-manager/releases/tag/v2.4.0)** (2026-12-29) · Vendor notified: **2026-12-17** · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Sigma File Manager** (a free, open-source file manager by Aleksey Hoffman; tested on version **2.3.0**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, Sigma File Manager does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with Sigma File Manager, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **Sigma File Manager**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
Get-Content ".\poc.zip" -Stream Zone.Identifier   # [ZoneTransfer] / ZoneId=3
# Extract poc.zip with Sigma File Manager, then inspect the extracted file:
Get-Item ".\bypass.bat" -Stream Zone.Identifier    # Could not open ... Zone.Identifier (absent)
```

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| Sigma File Manager extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

Verified on **Sigma File Manager 2.3.0**, Windows 11 x64. The extracted `bypass.bat` carried only a `:$DATA` stream — no `Zone.Identifier`.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** Sigma File Manager (file manager)
- **Vendor:** Aleksey Hoffman (open source)
- **Website:** https://github.com/aleksey-hoffman/sigma-file-manager
- **Version tested:** **2.3.0**
- **Affected versions:** `>= 2.0.0-beta.3, < 2.4.0` (VulnCheck) (range from the vendor)
- **Fixed version:** **[2.4.0](https://github.com/aleksey-hoffman/sigma-file-manager/releases/tag/v2.4.0)**, released 2026-12-29 ([pull request #756](https://github.com/aleksey-hoffman/sigma-file-manager/pull/756), [commit 81f262b](https://github.com/aleksey-hoffman/sigma-file-manager/commit/81f262b85431a3ae2e12227ebef11fb503e9d11f))

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Solution
Update to **2.4.0** or later. According to the vendor, drives that do not support named streams, such as FAT32, cannot keep the mark.

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file on Windows, matching Windows Explorer and compliant archivers.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-17** – Finding verified (Sigma File Manager 2.3.0, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction preserved it. Write-up prepared.
- **2026-12-17** – **Vendor notified** via private GitHub Security Advisory [GHSA-w929-3rg3-m6g7](https://github.com/aleksey-hoffman/sigma-file-manager/security/advisories/GHSA-w929-3rg3-m6g7) on the aleksey-hoffman/sigma-file-manager repository, requesting confirmation of the vulnerability. CVE assignment was pending at the time; public disclosure planned for the first hours of January 2027.
- **2026-12-26** – **Vendor confirmed.** Maintainer aleksey-hoffman: *"Yes, this is valid. I checked the ZIP extraction code in 2.3.0 and on main. Both extraction options create new files without carrying over the archive's Zone.Identifier on Windows."* He will preserve the mark for both extraction options and add a regression test, and asked for the CVE ID once VulnCheck assigns it.
- **2026-12-26** – **Vendor merged the fix** into the main branch ([pull request #756](https://github.com/aleksey-hoffman/sigma-file-manager/pull/756)).
- **2026-12-29** – **Vendor released the fix** in [2.4.0](https://github.com/aleksey-hoffman/sigma-file-manager/releases/tag/v2.4.0) and published the advisory.
- **2027-01-01** – Published in this repository.

## References
- [Sigma File Manager (GitHub)](https://github.com/aleksey-hoffman/sigma-file-manager)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
