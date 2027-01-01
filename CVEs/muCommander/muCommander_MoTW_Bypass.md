# muCommander Mark-of-the-Web (MoTW) Bypass Vulnerability

> Reported privately as GitHub Security Advisory (since 2026-12-29) · First reported in public issue [#1546](https://github.com/mucommander/mucommander/issues/1546) · CVE: [CVE-2026-163781](https://www.cve.org/CVERecord?id=CVE-2026-163781) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-qqrj-5gg5-cpqr) · Vendor notified: **2026-12-17** · Published: **2027-01-01**

> **Note:** This finding was first reported in a public GitHub issue, because the project had no private reporting channel at that time. The project enabled private vulnerability reporting on 2026-12-29, and the report was moved there the same day.

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **muCommander** (a free, open-source, cross-platform dual-pane file manager; tested on version **1.6.2**, Windows 11 x64). When extracting an archive that was downloaded from the Internet, muCommander does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with muCommander — by browsing into the archive and copying files out, or via its unpack command — the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **muCommander**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
Get-Content ".\poc.zip" -Stream Zone.Identifier   # [ZoneTransfer] / ZoneId=3
# Extract poc.zip with muCommander, then inspect the extracted file:
Get-Item ".\bypass.bat" -Stream Zone.Identifier    # Could not open ... Zone.Identifier (absent)
```

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| muCommander extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

Verified on **muCommander 1.6.2**, Windows 11 x64. The extracted `bypass.bat` carried only a `:$DATA` stream — no `Zone.Identifier`.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** muCommander (file manager)
- **Vendor:** muCommander project (open source)
- **Website:** https://www.mucommander.com/
- **Version tested:** **1.6.2** (current release)
- **Affected versions:** `<= 1.6.2-1` (VulnCheck). Independently tested on 1.6.2.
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
- **2026-12-17** – Finding verified (muCommander 1.6.2, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the muCommander-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction preserved it. Write-up prepared.
- **2026-12-17** – **Reported** via public GitHub issue [mucommander/mucommander#1546](https://github.com/mucommander/mucommander/issues/1546) (the project has no private advisory channel). A security policy to enable private reporting was proposed in [PR #1545](https://github.com/mucommander/mucommander/pull/1545). As this is a public disclosure in 2026, VulnCheck is expected to assign a **CVE-2026** identifier.
- **2026-12-28** – **Vendor responded** in [PR #1557](https://github.com/mucommander/mucommander/pull/1557) about the reporting process. Fixes go into the latest version only, without a fixed timeframe. The vendor has not commented on the finding itself.
- **2026-12-29** – **Vendor added a security policy** ([PR #1568](https://github.com/mucommander/mucommander/pull/1568)) and enabled private vulnerability reporting. The finding was resubmitted as private advisory, and the vendor was asked to confirm the behaviour.
- **2027-01-01** – Published in this repository.

## References
- [muCommander](https://www.mucommander.com/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
