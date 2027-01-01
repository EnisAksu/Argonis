# Cram Mark-of-the-Web (MoTW) Bypass Vulnerability

> Reported privately as GitHub Security Advisory · CVE: [CVE-2026-163772](https://www.cve.org/CVERecord?id=CVE-2026-163772) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-xw5q-gh4r-r4mc) · **Fixed in [2.0.2](https://github.com/lukr54/cram/releases/tag/v2.0.2)** (2026-12-29) · Vendor notified: **2026-12-16** (private advisory) · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Cram** (a modern multi-format archiver by lukr54 / Nexal IT, distributed as `Nexalit.Cram`; verified on versions **2.0.1**, 2.0.0 and 1.3.2, Windows 11 x64). When extracting an archive that was downloaded from the Internet, Cram does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with Cram (`cram x <archive>`), the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

Cram reads and extracts ZIP, 7z, tar, ISO and RAR (plus its own `.cram` format), so the issue applies to common downloaded archive types.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **Cram** (`cram x archive.zip`).
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
# Source archive — MoTW present
Get-Content ".\poc.zip" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3
#   HostUrl=https://example.com/download

# Extract with Cram, then inspect the extracted file:
cram x .\poc.zip -o .\out
Get-Item .\out\bypass.bat -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

**Control (same archive, same machine):** extracting via Windows Explorer produces `bypass.bat` **with** a `Zone.Identifier` stream (`ZoneId=3`), confirming the missing tag is specific to Cram and not standard Windows behavior.

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| Cram extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

**Fix verified** on Cram 2.0.2 (`cram x`, Windows 11 x64): every file extracted from a marked ZIP, 7z and tar.gz archive carried `ZoneId=3`. In the same test, 2.0.1 left all of them without a `Zone.Identifier`.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local — **Attack Complexity**: Low — **Privileges Required**: None — **User Interaction**: Required — **Scope**: Unchanged — **Impact**: C/I/A High

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** Cram (multi-format archiver)
- **Vendor / Author:** lukr54 / Nexal IT (Ulysses Horkan EI) — open source; distributed as `Nexalit.Cram`
- **Website:** https://github.com/lukr54/cram
- **Version tested:** **2.0.1** and **2.0.0**, both from the project's GitHub releases, and **1.3.2** (winget `Nexalit.Cram`)
- **Affected versions:** `>= 1.0.0, < 2.0.2` (VulnCheck) (range confirmed by the vendor)
- **Fixed version:** **[2.0.2](https://github.com/lukr54/cram/releases/tag/v2.0.2)**, released 2026-12-29 ([commit fde940e](https://github.com/lukr54/cram/commit/fde940ef330973bdec99e4b3aa5aff717e885be7))

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Solution
Update to **2.0.2** or later. According to the vendor, two cases are not covered: files extracted to a FAT32 volume, which cannot store the mark, and archives that Cram downloads itself (`cram dl`).

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file on Windows, matching Windows Explorer and compliant archivers.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-16** – Finding verified on Cram **2.0.0** (current) and **1.3.2**, Windows 11 x64, by Enis Aksu. Source archive carried `ZoneId=3`; the Cram-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction of the same archive preserved it.
- **2026-12-16** – Reported to the maintainer via GitHub **private security advisory** (reporter credited on publication). The project's SECURITY.md requests a 90-day coordinated-disclosure window.
- **2026-12-27** – No response from the maintainer after 11 days: no acknowledgement, confirmation or information about a fix. The project's SECURITY.md promises an acknowledgement within 7 days. The maintainer was told on the advisory and by email that publication is planned for 2027-01-01, with the option to ask for more time. CVE assignment was pending at the time.
- **2026-12-28** – **Retested on Cram 2.0.1** (Windows 11 x64), with the same method and a Windows Explorer control. The extracted file had no `Zone.Identifier`.
- **2026-12-28** – **Vendor confirmed the vulnerability** and reproduced it on 2.0.1. Every release from 1.0.0 is affected. The fix is written and will ship as 2.0.2 by 15 January 2027.
- **2026-12-29** – **Vendor released the fix** in [2.0.2](https://github.com/lukr54/cram/releases/tag/v2.0.2). Retested the same day: fixed.
- **2027-01-01** – Published in this repository.

## References
- [Cram (lukr54/cram)](https://github.com/lukr54/cram)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
