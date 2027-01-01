# Files (files-community) Mark-of-the-Web (MoTW) Bypass Vulnerability

> Reported privately as GitHub Security Advisory · CVE: [CVE-2026-163774](https://www.cve.org/CVERecord?id=CVE-2026-163774) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-68h7-4448-rhg6) · Vendor notified: **2026-12-17** (private advisory) · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Files** (a popular open-source Windows file manager by the Files Community, `files-community/Files`; tested on version **4.4.0**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, Files does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with the Files app's built-in archive handling, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **Files** (right-click → Extract).
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
# Source archive — MoTW present
Get-Content ".\poc.zip" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3
#   HostUrl=https://example.com/download

# Extract poc.zip with Files (right-click -> Extract) into a folder, then inspect:
Get-Item ".\bypass.bat" -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

**Control (same archive, same machine):** extracting the same `poc.zip` via Windows Explorer produces `bypass.bat` **with** a `Zone.Identifier` stream (`ZoneId=3`), confirming the missing tag is specific to Files and not standard Windows behavior.

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| Files extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

Verified on **Files 4.4.0** (`FilesCommunity.Files`), Windows 11 x64.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local — **Attack Complexity**: Low — **Privileges Required**: None — **User Interaction**: Required — **Scope**: Unchanged — **Impact**: C/I/A High

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** Files (Windows file manager)
- **Vendor / Project:** Files Community — open source (MIT), `files-community/Files`
- **Website:** https://files.community/ · https://github.com/files-community/Files
- **Version tested:** **4.4.0** (installed via winget `FilesCommunity.Files`)
- **Affected versions:** `<= 4.4` (VulnCheck)
- **Fixed version:** no release yet. The vendor merged the fix on 2026-12-28 ([pull request #19490](https://github.com/files-community/Files/pull/19490), [commit 3558142](https://github.com/files-community/Files/commit/3558142eb022731628dbcce8ba31901dc1517a6e)); it will be part of the release after 4.4.0. According to the pull request, opening a file directly from inside an archive and dragging it to other apps are not covered.

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file on Windows, matching Windows Explorer and compliant archivers.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-17** – Finding verified (Files 4.4.0, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the Files-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction of the same archive preserved it. Write-up prepared.
- **2026-12-17** – **Vendor notified:** reported to the maintainers via the GitHub private security advisory on `files-community/Files`. No GitHub CVE requested — CVE assignment was pending at the time. Public disclosure planned for the first hours of January 2027.
- **2026-12-27** – **Vendor responded:** the maintainer explained that the notification had not come through and will work on a fix for the next update.
- **2026-12-28** – **Vendor merged the fix** ([pull request #19490](https://github.com/files-community/Files/pull/19490)) and closed the advisory.
- **2027-01-01** – Published in this repository.

## References
- [Files (files-community/Files)](https://github.com/files-community/Files)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
