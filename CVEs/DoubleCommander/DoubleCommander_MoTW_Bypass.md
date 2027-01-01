# Double Commander Mark-of-the-Web (MoTW) Bypass Vulnerability

> Vendor notified: **2026-12-16** (private GitHub security advisory, doublecmd/doublecmd) · Vendor **accepted the report 2026-12-17** (maintainer disputes it is a vulnerability — see timeline) · **Fixed in [1.2.13](https://github.com/doublecmd/doublecmd/releases/tag/v1.2.13)** (2026-12-26) · CVE: [CVE-2026-163784](https://www.cve.org/CVERecord?id=CVE-2026-163784) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-4425-8pf5-67mq) · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Double Commander** (a free, open-source orthodox file manager; tested on version **1.2.12**, Windows 11 x64). When unpacking an archive that was downloaded from the Internet, Double Commander does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is unpacked with Double Commander's built-in archive handling, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim unpacks the archive using **Double Commander** (Unpack, Alt+F9).
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
# Source archive — MoTW present
Get-Content ".\poc.zip" -Stream Zone.Identifier
#   [ZoneTransfer] / ZoneId=3 / HostUrl=https://example.com/download

# Unpack with Double Commander (Alt+F9) into .\out, then inspect:
Get-Item .\out\bypass.bat -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

**Controls (same archive, same machine):** unpacking the same `poc.zip` with **Total Commander** and with **FreeCommander** produced `bypass.bat` **with** a `Zone.Identifier` stream (`ZoneId=3`), as did Windows Explorer — confirming the missing tag is specific to Double Commander, not standard Windows behavior or a property of the archive.

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| Double Commander unpack → `bypass.bat` | **MISSING** |
| Control: Total Commander unpack → `bypass.bat` | PRESENT (`ZoneId=3`) |
| Control: FreeCommander unpack → `bypass.bat` | PRESENT (`ZoneId=3`) |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local — **Attack Complexity**: Low — **Privileges Required**: None — **User Interaction**: Required — **Scope**: Unchanged — **Impact**: C/I/A High

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** Double Commander (orthodox file manager)
- **Vendor / Author:** Alexander Koblov and the Double Commander team — open source (GPL)
- **Website:** https://doublecmd.sourceforge.io/ · https://github.com/doublecmd/doublecmd
- **Version tested:** **1.2.12** (installed via winget `alexx2000.DoubleCommander`)
- **Affected versions:** `< 1.2.13` (VulnCheck)
- **Fixed version:** **[1.2.13](https://github.com/doublecmd/doublecmd/releases/tag/v1.2.13)** (released 2026-12-26), per the maintainer; fix commit [`afa43cdb3f`](https://github.com/doublecmd/doublecmd/commit/afa43cdb3f512038502c6c7a4fa48dc4276da5bb). Confirmed by the reporter on 2026-12-28 with a ZIP archive.

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Suggested Remediation
When unpacking an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file on Windows, matching Windows Explorer and the other file managers tested (Total Commander, FreeCommander).

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-16** – Finding verified (Double Commander 1.2.12, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the Double Commander–unpacked file had no `Zone.Identifier`, while Total Commander, FreeCommander and Windows Explorer control extractions of the same archive all preserved it. Write-up prepared.
- **2026-12-16** – **Vendor notified:** reported privately to the maintainer via the GitHub "Report a vulnerability" security advisory on `doublecmd/doublecmd`. Reporter credited (EnisAksu). No GitHub CVE requested — CVE assignment was pending at the time. Public disclosure (write-up + published advisory) planned for the first hours of January 2027.
- **2026-12-17** – **Vendor accepted the report** (maintainer alexx2000 clicked "accept this report"), while stating a personal view that he **does not consider MotW non-propagation a bug or vulnerability** ("If I've unpacked a file, it means I want to open it and I understand the risk"). The reporter responded that the issue matters in practice: a phishing-delivered archive that already carries MotW has that protection **removed** by Double Commander on unpack, disrupting SmartScreen / Office Protected View for downstream users. **Net status:** vendor confirmed the behavior exists and accepted the advisory, but regards it as by-design (a *disputed* stance, consistent with the NVD-disputed MotW-on-extraction class, e.g. PeaZip/WinZip). No fix committed.
- **2026-12-26** – **Vendor fixed the issue in 1.2.13:** the maintainer commented on the advisory, "Setting Zone.Identifier on extract added to DC 1.2.13." Version 1.2.13 was released the same day. Fix commit "ADD: Preserve zone/quarantine attribute when extracting from an archive": [`5fdd7d62ff`](https://github.com/doublecmd/doublecmd/commit/5fdd7d62ff66523617db19b27e1fbf458159d0da) on `master` (2026-12-22), backported as [`afa43cdb3f`](https://github.com/doublecmd/doublecmd/commit/afa43cdb3f512038502c6c7a4fa48dc4276da5bb) (2026-12-23) and included in 1.2.13. It copies the archive's `Zone.Identifier` to the extracted files, controlled by a new `Quarantine` extract setting that is on by default on Windows. The advisory remained unpublished as of this date.
- **2026-12-28** – **Retested on Double Commander 1.2.13** (Windows 11 x64), with the same method and a Windows Explorer control. The fix works: the file extracted from the ZIP archive carried `ZoneId=3`.
- **2027-01-01** – Published in this repository.

## References
- [Double Commander](https://doublecmd.sourceforge.io/) · [GitHub](https://github.com/doublecmd/doublecmd)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
