# KDE Ark Mark-of-the-Web (MoTW) Bypass Vulnerability

> CVE: pending · Vendor notified: **2026-12-16** — KDE Security · KDE is aware of the behaviour and has no plans to change it. · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in the **Windows build of KDE Ark** (archive manager; tested on version **26.12.0**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, Ark does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

Unlike several other targets documented in this repository, **Ark is actively maintained**, so this was reported to the KDE project before publication.

## Vulnerability Description
When a ZIP archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with Ark on Windows, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

Mark-of-the-Web is a Windows-specific protection. Ark originates on Linux (where no such tag exists), but the Windows Explorer ZIP handler and other archivers on Windows mark extracted files with the archive's zone. Ark's Windows build does not.

## Exploitation Chain
1. Attacker creates a `.ZIP` file containing a malicious script or executable (e.g., `.bat`).
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **KDE Ark** (GUI "Extract", or file-manager integration / `ark --batch`).
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
# Source archive — MoTW present
Get-Content ".\poc.zip" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3
#   HostUrl=https://example.com/download

# Extract with Ark, then:
Get-Item .\bypass.bat -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

**Control (same archive, same machine):** extracting via Windows Explorer produces `bypass.bat` **with** a `Zone.Identifier` stream (`ZoneId=3`), confirming the missing tag is specific to Ark and not standard Windows behavior.

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| Ark extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

Reproduced using Ark's headless extraction path (the same extraction code the GUI and file-manager integration invoke):

```powershell
$ark = "$env:LOCALAPPDATA\Programs\Ark\bin\ark.exe"
& $ark --batch --destination ".\out" ".\poc.zip"
Get-Item ".\out\bypass.bat" -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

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
- **Product:** KDE Ark (archive manager), **Windows build**
- **Vendor / Project:** KDE Community (actively maintained)
- **Website:** https://apps.kde.org/ark/
- **Version tested:** **26.12.0** (`ark.exe`, installed via winget `KDE.Ark`; a KDE-signed CI build, see timeline)
- **Affected versions:** **<= 26.12.0** (Windows builds; earlier versions likely affected)
- **Fixed version:** none. KDE is aware of the behaviour and has no plans to change it.

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, the Windows build should write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file — matching the behavior of Windows Explorer and compliant archivers. On Windows this is typically done via `IAttachmentExecute` / `IZoneIdentifier` or by writing the ADS directly.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-16** – Finding verified (KDE Ark 26.12.0, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; Ark-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction of the same archive preserved it.
- **2026-12-16** – Vendor notified by email to KDE Security. Public disclosure (this write-up + GitHub Security Advisory / CVE) planned for early January 2027.
- **2026-12-27** – **Vendor responded (KDE).** The vendor did not contest that the extracted file has no `Zone.Identifier`. It regards MotW propagation as a missing feature rather than a security issue, and stated that Ark is not officially released or supported on Windows. It has no plans to change the behaviour.
- **2026-12-27** – **Origin of the tested build checked.** The winget package `KDE.Ark` is published by KDE e.V., downloads from `cdn.kde.org`, and its installer is code-signed by K Desktop Environment e.V. It is a CI build: apps.kde.org lists the Windows download under "Nightly installers", intended for testing, and there is no stable Windows release.
- **2027-01-01** – Published in this repository.

## References
- [KDE Ark](https://apps.kde.org/ark/)
- [KDE Security — reporting](https://kde.org/info/security/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
