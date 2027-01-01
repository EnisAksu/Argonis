# ExtractNow Mark-of-the-Web (MoTW) Bypass Vulnerability

> CVE: [CVE-2026-163775](https://www.cve.org/CVERecord?id=CVE-2026-163775) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-fw95-w58p-32xj) · Vendor notified: **2026-12-16** (Nathan Moinvaziri, by email) — author responded: software end-of-life, will not fix · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **ExtractNow** (freeware batch-extraction utility by Nathan Moinvaziri; tested on version **4.8.3.0**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, ExtractNow does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with ExtractNow, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

ExtractNow performs extraction through bundled archive backends (e.g. the 7-Zip library). Those backends do not stamp the Mark-of-the-Web by default, and ExtractNow does not add it, so the tag is not passed on. The behavior is not documented as intentional.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **ExtractNow** (drag-and-drop / batch extract).
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
A real downloaded archive `bypass nested.zip` carrying `ZoneId=3` (from a Google Drive download), containing `bypass normal.zip`:

```powershell
# Source archive — MoTW present (real download)
Get-Content ".\bypass nested.zip" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3
#   HostUrl=https://drive.usercontent.google.com/download?id=...

# Extract with ExtractNow, then inspect the extracted file:
Get-Item ".\bypass normal.zip" -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

| Step | Zone.Identifier |
|---|---|
| Source archive `bypass nested.zip` | PRESENT (`ZoneId=3`) |
| ExtractNow extract → `bypass normal.zip` | **MISSING** |
| Control: Windows Explorer extract | PRESENT (`ZoneId=3`) |

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local — **Attack Complexity**: Low — **Privileges Required**: None — **User Interaction**: Required — **Scope**: Unchanged — **Impact**: C/I/A High

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** ExtractNow
- **Vendor / Author:** Nathan Moinvaziri
- **Website:** https://www.extractnow.com/
- **Version tested:** **4.8.3.0** (installed via winget `NathanMoinvaziri.ExtractNow`)
- **Affected versions:** `<= 4.8.3.0` (VulnCheck)
- **Fixed version:** none — the author confirmed (2026-12-16) that ExtractNow is no longer supported (end-of-life); no fix will be issued

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file, matching Windows Explorer and compliant archivers. Where extraction is delegated to a backend library that does not propagate MoTW by default, enable that option or stamp the ADS after extraction.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-16** – Finding verified (ExtractNow 4.8.3.0, Windows 11 x64) by Enis Aksu. A real downloaded archive carried `ZoneId=3`; the ExtractNow-extracted file had no `Zone.Identifier`.
- **2026-12-16** – Vendor notified by email to the author, Nathan Moinvaziri (by email).
- **2026-12-16** – **Vendor responded** (Nathan Moinvaziri): "This software is no longer supported. Please find an alternative." The author did not dispute the finding but declined to fix it, as ExtractNow is end-of-life. CVE assignment was pending at the time; public disclosure (this write-up + GitHub Security Advisory) planned for the first hours of January 2027.
- **2027-01-01** – Published in this repository.

## References
- [ExtractNow](https://www.extractnow.com/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
