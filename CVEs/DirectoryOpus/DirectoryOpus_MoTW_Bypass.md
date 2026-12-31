# Directory Opus Mark-of-the-Web (MoTW) Bypass Vulnerability

> CVE: pending · Vendor notified: **2026-12-17** (GP Software) · GPSoftware is aware of the behaviour and has no plans to change it. · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Directory Opus** (a commercial file-manager and archive utility by GP Software; tested on version **13.26.0.0**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, Directory Opus does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with Directory Opus — by browsing into the archive and copying files out, or via its Extract command — the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

Directory Opus is a widely used commercial Windows file manager with its own built-in archive handling (ZIP and, via plugins, other formats), so the issue applies to common downloaded archive types on Windows.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **Directory Opus**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
# Source archive — MoTW present
Get-Content ".\poc.zip" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3
#   HostUrl=https://example.com/download

# Extract poc.zip with Directory Opus into a folder, then inspect the extracted file:
Get-Item ".\bypass.bat" -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

**Control (same archive, same machine):** extracting the same `poc.zip` via Windows Explorer produces `bypass.bat` **with** a `Zone.Identifier` stream (`ZoneId=3`), confirming the missing tag is specific to Directory Opus and not standard Windows behavior.

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| Directory Opus extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

Verified on **Directory Opus 13.26.0.0** (GP Software), Windows 11 x64. The extracted `bypass.bat` carried only a `:$DATA` stream — no `Zone.Identifier`.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local — **Attack Complexity**: Low — **Privileges Required**: None — **User Interaction**: Required — **Scope**: Unchanged — **Impact**: C/I/A High

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** Directory Opus (file manager / archive utility)
- **Vendor:** GP Software
- **Website:** https://www.gpsoft.com.au/
- **Version tested:** **13.26.0.0** (current release)
- **Affected versions:** **<= 13.26** (earlier versions likely affected)
- **Fixed version:** none. GPSoftware is aware of the behaviour and has no plans to change it.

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
- **2026-12-17** – Finding verified (Directory Opus 13.26.0.0, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the Directory Opus-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction of the same archive preserved it. Write-up prepared.
- **2026-12-17** – **Vendor notified** by email to GP Software, requesting confirmation of the vulnerability. CVE pending; public disclosure planned for the first hours of January 2027.
- **2026-12-27** – **Vendor responded (GPSoftware).** The vendor did not contest the test result or claim that Directory Opus propagates MotW on extraction. Its objection is to the underlying expectation: it considers propagating MotW additional functionality rather than a requirement, and therefore does not regard its absence as a vulnerability. It has no plans to change the behaviour.
- **2027-01-01** – Published in this repository.

## References
- [7-Zip MoTW bypass — CVE-2025-0411 (NVD)](https://nvd.nist.gov/vuln/detail/CVE-2025-0411)
- [WinRAR MoTW bypass — CVE-2025-31334 (NVD)](https://nvd.nist.gov/vuln/detail/CVE-2025-31334)
- [Directory Opus — GP Software](https://www.gpsoft.com.au/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
