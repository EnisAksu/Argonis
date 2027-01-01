# Multi Commander Mark-of-the-Web (MoTW) Bypass Vulnerability

> CVE: [CVE-2026-163780](https://www.cve.org/CVERecord?id=CVE-2026-163780) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-5c7m-2572-c2rm) · Vendor notified: **2026-12-17** (Mathias Svensson) · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Multi Commander** (a free dual-pane file manager with built-in archive handling, by Mathias Svensson; tested on version **16.6.0.3245**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, Multi Commander does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with Multi Commander — by browsing into the archive and copying files out, or via its Unpack/Extract command — the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

Multi Commander is a widely used free Windows file manager with its own built-in archive handling (ZIP and other formats), so the issue applies to common downloaded archive types on Windows.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **Multi Commander**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
# Source archive — MoTW present
Get-Content ".\poc.zip" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3
#   HostUrl=https://example.com/download

# Extract poc.zip with Multi Commander into a folder, then inspect the extracted file:
Get-Item ".\bypass.bat" -Stream Zone.Identifier
#   Could not open the alternate data stream 'Zone.Identifier' ...  (stream absent)
```

**Control (same archive, same machine):** extracting the same `poc.zip` via Windows Explorer produces `bypass.bat` **with** a `Zone.Identifier` stream (`ZoneId=3`), confirming the missing tag is specific to Multi Commander and not standard Windows behavior.

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| Multi Commander extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

Verified on **Multi Commander 16.6.0.3245** (Mathias Svensson), Windows 11 x64. The extracted `bypass.bat` carried only a `:$DATA` stream — no `Zone.Identifier`.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local — **Attack Complexity**: Low — **Privileges Required**: None — **User Interaction**: Required — **Scope**: Unchanged — **Impact**: C/I/A High

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** Multi Commander (file manager / archive utility)
- **Vendor:** Mathias Svensson
- **Website:** https://multicommander.com/
- **Version tested:** **16.6.0.3245** (current release)
- **Affected versions:** `<= 16.6.0.3245` (VulnCheck)
- **Fixed version:** none known at the time of publication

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
- **2026-12-17** – Finding verified (Multi Commander 16.6.0.3245, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the Multi Commander-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction of the same archive preserved it. Write-up prepared.
- **2026-12-17** – **Vendor notified** by email to Mathias Svensson, requesting confirmation of the vulnerability. CVE assignment was pending at the time; public disclosure planned for the first hours of January 2027.
- **2026-12-27** – Reminder sent by email, with the publication date and an offer to allow more time.
- **2026-12-28** – Contacted again through the issue form on the vendor's website. No reply received so far.
- **2027-01-01** – Published in this repository.

## References
- [Multi Commander](https://multicommander.com/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
