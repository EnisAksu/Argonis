# 360 Zip Mark-of-the-Web (MoTW) Bypass Vulnerability

> CVE: [CVE-2026-163777](https://www.cve.org/CVERecord?id=CVE-2026-163777) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-ffmv-v5hp-hqrj) · Vendor notified: **2026-12-16** — 360SRC · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **360 Zip** (360 压缩; freeware archive utility from Qihoo 360; tested on version **1.0.0.1041**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, 360 Zip does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with 360 Zip, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

This is the same class of flaw documented across this repository for other archivers.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **360 Zip** (toolbar "Unzip to" / "Quickly unzip", or shell integration).
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
A real downloaded archive `bypass nested.zip` carrying `ZoneId=3` (from a Google Drive download), containing `bypass normal.zip`:

```powershell
# Source archive — MoTW present (real download)
Get-Content ".\bypass nested.zip" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3
#   HostUrl=https://drive.usercontent.google.com/download?id=...

# Extract with 360 Zip, then inspect the extracted file:
Get-Item ".\bypass normal.zip" -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

| Step | Zone.Identifier |
|---|---|
| Source archive `bypass nested.zip` | PRESENT (`ZoneId=3`) |
| 360 Zip extract → `bypass normal.zip` | **MISSING** |
| Control: Windows Explorer extract | PRESENT (`ZoneId=3`) |

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local — **Attack Complexity**: Low — **Privileges Required**: None — **User Interaction**: Required — **Scope**: Unchanged — **Impact**: C/I/A High

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** 360 Zip (360 压缩)
- **Vendor:** Qihoo 360 (360 Security Technology Inc.)
- **Website:** https://www.360totalsecurity.com/ (360 Zip is bundled/distributed by 360)
- **Version tested:** **1.0.0.1041** (installed via winget `360.360Zip`)
- **Affected versions:** `<= 1.0.0.1041` (VulnCheck)
- **Fixed version:** none known at the time of publication

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file, matching Windows Explorer and compliant archivers.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-16** – Finding verified (360 Zip 1.0.0.1041, Windows 11 x64) by Enis Aksu. A real downloaded archive carried `ZoneId=3`; the 360 Zip–extracted file had no `Zone.Identifier`.
- **2026-12-16** – Vendor notified by email to 360 Security Response Center. Public disclosure (this write-up + GitHub Security Advisory / CVE) planned for early January 2027.
- **2026-12-27** – Reminder sent by email, with the publication date and an offer to allow more time.
- **2026-12-28** – Second reminder sent by email. The confirmation of receipt described in the vendor's [policy](https://security.360.cn/en/policy.html) and any other reply have not been received so far.
- **2027-01-01** – Published in this repository.

## References
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
