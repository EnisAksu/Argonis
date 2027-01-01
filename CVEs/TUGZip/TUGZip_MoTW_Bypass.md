# TUGZip Mark-of-the-Web (MoTW) Bypass Vulnerability

> CVE: [CVE-2026-163776](https://www.cve.org/CVERecord?id=CVE-2026-163776) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-qwgp-27wf-8m8v) · Vendor notified: **2026-12-16** (by email) · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **TUGZip** (freeware archive utility; tested on version **3.5.0.0**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, TUGZip does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When a ZIP archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with TUGZip, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

This is the same class of flaw documented across this repository for other archivers (e.g. IZArc, Bandizip, PeaZip, Zipware, Express ZIP, ZipGenius).

## Exploitation Chain
1. Attacker creates a `.ZIP` file containing a malicious script or executable (e.g., `.bat`).
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **TUGZip**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
# Source archive — MoTW present
Get-Content ".\poc.zip" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3
#   HostUrl=https://example.com/download

# Extract with TUGZip 3.5 (GUI: open poc.zip, Extract), then:
Get-Item .\bypass.bat -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

**Control (same archive, same machine):** extracting via Windows Explorer produces `bypass.bat` **with** a `Zone.Identifier` stream (`ZoneId=3`), confirming the missing tag is specific to TUGZip and not standard Windows behavior.

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| TUGZip extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local (the victim extracts and opens a file from a downloaded archive)
- **Attack Complexity**: Low
- **Privileges Required**: None
- **User Interaction**: Required (victim extracts and runs the file)
- **Scope**: Unchanged
- **Impact**: Code Execution (Confidentiality / Integrity / Availability: High)

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** TUGZip (freeware archive utility)
- **Vendor / Author:** Christian Kindahl (Copyright © 2002–2008)
- **Website:** http://www.tugzip.com (project site defunct at time of writing)
- **Version tested:** **3.5.0.0** (`TUGZip.exe`, FileVersion/ProductVersion 3.5.0.0; latest public release, 2008)
- **Affected versions:** `<= 3.5.0.0` (VulnCheck) (all current releases)
- **Fixed version:** none — the project has been unmaintained since 2008

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file, matching the behavior of Windows Explorer and compliant archivers. Because TUGZip is unmaintained, users should be advised to extract downloaded archives with an archiver that preserves MoTW, or with Windows Explorer.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-16** – Finding verified (TUGZip 3.5.0.0, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; TUGZip-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction of the same archive preserved it.
- **2026-12-16** – **Vendor notified:** reported to the author, Christian Kindahl, by email (by email), requesting confirmation of the vulnerability. The project has been unmaintained since 2008, so a fix is not expected. CVE assignment was pending at the time; public disclosure (this write-up + GitHub Security Advisory) planned for the first hours of January 2027.
- **2026-12-27** – Reminder sent by email, with the publication date and an offer to allow more time. No reply received so far.
- **2027-01-01** – Published in this repository.

## References
- [TUGZip (project site, defunct)](http://www.tugzip.com)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
