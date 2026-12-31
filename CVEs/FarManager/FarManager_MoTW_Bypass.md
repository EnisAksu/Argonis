# Far Manager Mark-of-the-Web (MoTW) Bypass Vulnerability

> Reported privately as GitHub Security Advisory · CVE: pending · Vendor notified: **2026-12-17** (private advisory, FarGroup/FarManager) · The maintainer is aware of the behaviour and considers MotW propagation a feature request. · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Far Manager** (a free, open-source orthodox file and archive manager; tested on versions **3.0.6699** and **3.0.6767** (x64), Windows 11 x64). When extracting an archive that was downloaded from the Internet — via Far Manager's archive plugins (e.g., the bundled 7-Zip / ArcLite plugin) — Far Manager does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is opened and extracted with Far Manager, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **Far Manager**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
Get-Content ".\poc.zip" -Stream Zone.Identifier   # [ZoneTransfer] / ZoneId=3
# Enter poc.zip in Far Manager and extract bypass.bat, then inspect it:
Get-Item ".\bypass.bat" -Stream Zone.Identifier    # Could not open ... Zone.Identifier (absent)
```

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| Far Manager extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

Verified on **Far Manager 3.0.6699 and 3.0.6767 (x64)**, Windows 11 x64. The extracted `bypass.bat` carried only a `:$DATA` stream — no `Zone.Identifier`.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** Far Manager (file / archive manager)
- **Vendor:** Far Group / Far Manager project (open source)
- **Website:** https://www.farmanager.com/
- **Version tested:** **3.0.6767 (x64)** (current stable release) and **3.0.6699 (x64)**
- **Affected versions:** **<= 3.0.6767** (earlier versions likely affected)
- **Fixed version:** none. No version or timeframe is planned. The maintainer is aware of the behaviour and considers MotW propagation a feature request.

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
- **2026-12-17** – Finding verified (Far Manager 3.0.6699 x64, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the Far Manager-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction preserved it. Write-up prepared.
- **2026-12-17** – **Vendor notified** via private GitHub Security Advisory on the FarGroup/FarManager repository, requesting confirmation of the vulnerability. CVE pending; public disclosure planned for the first hours of January 2027.
- **2026-12-18** – **Maintainer responded.** The maintainer did not contest the test result. The objection is to the underlying expectation: without an official Microsoft requirement for third-party software to propagate MotW, the maintainer considers it a feature request rather than a vulnerability. No fix has been announced.
- **2026-12-27** – **Maintainer on a fix:** there is neither a planned version nor a timeframe; it may be added at some point if there is user demand.
- **2026-12-28** – **Retested on Far Manager 3.0.6767** (Windows 11 x64), with the same method and a Windows Explorer control. The extracted file had no `Zone.Identifier`.
- **2027-01-01** – Published in this repository.

## References
- [Far Manager](https://www.farmanager.com/)
- [Far Manager (GitHub)](https://github.com/FarGroup/FarManager)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
