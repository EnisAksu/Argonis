# fman Mark-of-the-Web (MoTW) Bypass Vulnerability

> Reported privately as GitHub Security Advisory · CVE: [CVE-2026-163787](https://www.cve.org/CVERecord?id=CVE-2026-163787) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-63qf-mj5g-3r4c) · Vendor notified: **2026-12-17** (private advisory, mherrmann/fman) · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **fman** (a commercial cross-platform dual-pane file manager by Michael Herrmann; tested on versions **1.7.3** and **1.7.5**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, fman does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with fman — by browsing into the archive and copying files out, or via its unpack command — the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **fman**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
Get-Content ".\poc.zip" -Stream Zone.Identifier   # [ZoneTransfer] / ZoneId=3
# Extract poc.zip with fman, then inspect the extracted file:
Get-Item ".\bypass.bat" -Stream Zone.Identifier    # Could not open ... Zone.Identifier (absent)
```

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| fman extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

Verified on **fman 1.7.3 and 1.7.5**, Windows 11 x64. The extracted `bypass.bat` carried only a `:$DATA` stream — no `Zone.Identifier`.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** fman (file manager)
- **Vendor:** Michael Herrmann
- **Website:** https://fman.io/
- **Version tested:** **1.7.5** (newest Windows release) and **1.7.3** (winget)
- **Affected versions:** `<= 1.7.5` (VulnCheck)
- **Fixed version:** none. The vendor does not plan to publish a fix, at least for now.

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
- **2026-12-17** – Finding verified (fman 1.7.3, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the fman-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction preserved it. Write-up prepared.
- **2026-12-17** – **Vendor notified** via private GitHub Security Advisory on the mherrmann/fman repository, requesting confirmation of the vulnerability. CVE assignment was pending at the time; public disclosure planned for the first hours of January 2027.
- **2026-12-28** – **Retested on fman 1.7.5** (Windows 11 x64), with the same method and a Windows Explorer control. The extracted file had no `Zone.Identifier`.
- **2026-12-28** – **Vendor responded:** confirmed receipt of the report and does not plan to publish a fix, at least for now.
- **2027-01-01** – Published in this repository.

## References
- [fman](https://fman.io/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
