# arc (mholt/archiver) Mark-of-the-Web (MoTW) Bypass Vulnerability

> Vendor notified: **2026-12-27** (Matt Holt, via the email address in the repository's SECURITY.md; the repository itself has been archived since 2024-11-19) · CVE: [CVE-2026-163778](https://www.cve.org/CVERecord?id=CVE-2026-163778) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-j3v3-q984-jqj9) · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **arc**, the command-line archiver from the `mholt/archiver` project (tested on version **3.5.0**, the last released binary, Windows 11 x64). When extracting an archive that was downloaded from the Internet, arc does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with arc (`arc unarchive`), the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

arc extracts zip, tar and its compressed variants, rar (read), and more, so the issue applies to common downloaded archive types on Windows.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **arc** (`arc unarchive archive.zip out`).
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
Get-Content ".\poc.zip" -Stream Zone.Identifier     # [ZoneTransfer] / ZoneId=3
arc unarchive .\poc.zip .\out
Get-Item .\out\bypass.bat -Stream Zone.Identifier    # stream absent
```

**Control (same archive, same machine):** Windows Explorer extraction yields `bypass.bat` **with** `Zone.Identifier` (`ZoneId=3`), confirming the missing tag is specific to arc.

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| arc extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)

CWEs: CWE-693 (Protection Mechanism Failure), CWE-668 (Exposure of Resource to Wrong Sphere)

## Affected Products
- **Product:** arc (CLI) from the `mholt/archiver` project
- **Vendor / Author:** Matt Holt (mholt) — open source
- **Website:** https://github.com/mholt/archiver
- **Version tested:** **3.5.0** (last released binary; 3.5.1 is source-only)
- **Affected versions:** `<= 3.5.1` (VulnCheck) (3.5.1 is a source-only release and was not tested)
- **Fixed version:** none expected — the project is **archived/deprecated** (succeeded by the `mholt/archives` library, which does not ship the `arc` CLI)

## Impact
- Bypasses SmartScreen and the Open-File security warning
- Enables execution of untrusted scripts and executables in the current user's context

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`) to each extracted file on Windows. As the CLI is deprecated, users should prefer a maintained archiver that preserves MoTW, or Windows Explorer.

## Discoverer
**Enis Aksu** — [GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-16** – Finding verified (arc 3.5.0, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the arc-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction preserved it. The repository has been archived and read-only since 2024-11-19, so private advisories are disabled. Its SECURITY.md lists an email address for vulnerability reports.
- **2026-12-27** – **Vendor notified** by email to Matt Holt, at the address in the repository's SECURITY.md. Asked him to confirm the behaviour and that no fix will follow, as the project is archived.
- **2027-01-01** – Published in this repository.

## References
- [mholt/archiver (archived)](https://github.com/mholt/archiver)
- [mholt/archives (successor library)](https://github.com/mholt/archives)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
