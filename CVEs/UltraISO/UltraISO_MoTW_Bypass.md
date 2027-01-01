# UltraISO Mark-of-the-Web (MoTW) Bypass Vulnerability

> CVE: [CVE-2026-163783](https://www.cve.org/CVERecord?id=CVE-2026-163783) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-56cx-vw4q-x48v) · Vendor notified: **2026-12-17** (EZB Systems, Inc.) · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **UltraISO** (a commercial disk-image utility by EZB Systems, Inc.; tested on version **9.76**, Windows 11 x64). When extracting files from a disk image that was downloaded from the Internet, UltraISO does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source image to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When a disk image downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is opened in UltraISO and its contents are extracted to disk, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the source image is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

Malicious ISO/IMG disk images are a well-established malware-delivery vector precisely because they can smuggle payloads past MoTW-based defenses. UltraISO is a widely used tool for opening and extracting such images, so a missing Mark-of-the-Web directly undermines the user's protection. (UltraISO handles disk-image formats — ISO, BIN, IMG, NRG, MDF and others — rather than general archives such as ZIP.)

## Exploitation Chain
1. Attacker creates a disk image (e.g., ISO) containing a malicious script or executable.
2. The image is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the image with MoTW (`ZoneId=3`).
4. Victim opens the image in **UltraISO** and extracts its contents.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source image `poc.iso` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
# Source image — MoTW present
Get-Content ".\poc.iso" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3
#   HostUrl=https://example.com/download

# Open poc.iso in UltraISO and Extract To a folder, then inspect the extracted file:
Get-Item ".\bypass.bat" -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

**Control (same machine):** extracting the same `poc.iso`'s contents via Windows Explorer (mount + copy, post-Windows 11 MoTW-on-mount behavior) produces files **with** a `Zone.Identifier` stream (`ZoneId=3`), confirming the missing tag is specific to UltraISO and not standard Windows behavior.

| Step | Zone.Identifier |
|---|---|
| Source image `poc.iso` | PRESENT (`ZoneId=3`) |
| UltraISO extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer (mount + copy) → `bypass.bat` | PRESENT (`ZoneId=3`) |

Verified on **UltraISO 9.76** (EZB Systems, Inc.), Windows 11 x64. The extracted `bypass.bat` carried only a `:$DATA` stream — no `Zone.Identifier`.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local — **Attack Complexity**: Low — **Privileges Required**: None — **User Interaction**: Required — **Scope**: Unchanged — **Impact**: C/I/A High

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** UltraISO (disk-image utility)
- **Vendor:** EZB Systems, Inc.
- **Website:** https://www.ezbsystems.com/ultraiso/
- **Version tested:** **9.76** (current release)
- **Affected versions:** `<= 9.76` (VulnCheck)
- **Fixed version:** none known at the time of publication

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables from downloaded disk images**
- **May lead to malware execution in the context of the current user**

## Suggested Remediation
When extracting files from a disk image that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file on Windows, matching Windows Explorer and compliant tools.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-17** – Finding verified (UltraISO 9.76, Windows 11 x64) by Enis Aksu. Source image `poc.iso` carried `ZoneId=3`; the UltraISO-extracted file had no `Zone.Identifier`, while a Windows Explorer control preserved it. Write-up prepared.
- **2026-12-17** – **Vendor notified** by email to EZB Systems, Inc., requesting confirmation of the vulnerability. CVE assignment was pending at the time; public disclosure planned for the first hours of January 2027.
- **2026-12-27** – Reminder sent by email, with the publication date and an offer to allow more time.
- **2026-12-28** – Contacted again through further email addresses of the vendor. No reply received so far.
- **2027-01-01** – Published in this repository.

## References
- [UltraISO](https://www.ezbsystems.com/ultraiso/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
