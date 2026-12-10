# ZipGenius X Console Mark-of-the-Web (MoTW) Bypass Vulnerability (CVE-2026-149214)

> GitHub Security Advisory: [GHSA-rwg2-ffq3-x3wx](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-rwg2-ffq3-x3wx)

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **ZipGenius X Console** (`zg`, the command-line archive utility; tested on build **10.0.2.201**, Windows x64). The tool does not propagate the MoTW from a downloaded archive to the files it extracts, so extracted files appear trusted and malicious scripts or executables can run without triggering Windows security dialogs.

This is the same class of flaw found in the **ZipGenius X desktop application 10.0.5.0** ([GHSA-jh2j-2hfh-3c56](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-jh2j-2hfh-3c56)); this write-up and advisory cover the **command-line console** as a separate product and separate CVE.

## Vulnerability Description
When a ZIP archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with `zg -extract`, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates a `.ZIP` file containing a malicious script or executable (e.g., `.bat`).
2. The archive is distributed (e.g., via phishing, a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW.
4. Victim extracts the archive using **ZipGenius X Console** (`zg -extract`).
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `bypass normal.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
# Source archive — MoTW present
Get-Content ".\bypass normal.zip" -Stream Zone.Identifier
#   [ZoneTransfer]
#   ZoneId=3

# Extract with the console
zg.exe -extract ".\bypass normal.zip" .\out R1 F1 O0

# Extracted file — MoTW absent
Get-Item .\out\bypass.bat -Stream Zone.Identifier
#   Get-Item : ... stream 'Zone.Identifier' does not exist
```

**Control (same archive, same machine):** extracting via Windows Explorer produces `out\bypass.bat` **with** a `Zone.Identifier` stream (`ZoneId=3`), confirming the dropped tag is specific to ZipGenius X Console and not standard Windows behavior.

| Step | Zone.Identifier |
|---|---|
| Source archive `bypass normal.zip` | PRESENT (`ZoneId=3`) |
| `zg.exe -extract` → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

## CVSS Score
**CVSS v3.1 Base Score**: **8.8 – High** (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Network (archive delivered over the Internet)
- **Attack Complexity**: Low
- **Privileges Required**: None
- **User Interaction**: Required (victim extracts and runs the file)
- **Scope**: Unchanged
- **Impact**: Code Execution (Confidentiality / Integrity / Availability: High)

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** ZipGenius X Console (`zg`), command-line archive utility
- **Vendor:** The ZipGenius Team (M.So.Ft.)
- **Source:** https://github.com/zipgenius/zgx_console (GPL-3.0)
- **Version tested:** **10.0.2.201** (portable `win-x64`, release `v10.0.2`; build `10.0.2.201+c48e3bbc187ea59e7319908d3be1981baa24a6d7`)
- **Affected versions:** **<= 10.0.2.201**
- **Fixed version:** none known at time of writing

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file, matching the behavior of Windows Explorer and compliant archivers.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-09** – Finding verified (ZipGenius X Console 10.0.2.201, win-x64) and publicly disclosed in this repository and as GitHub Security Advisory [GHSA-rwg2-ffq3-x3wx](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-rwg2-ffq3-x3wx) by Enis Aksu. Vendor issue filed with the exact code path: [zipgenius/zgx_console#4](https://github.com/zipgenius/zgx_console/issues/4).
- **2026-12-10** – **CVE-2026-149214** assigned and published by the VulnCheck CNA ("ZipGenius X Console through 10.0.2.201 Mark-of-the-Web Bypass via Archive Extraction"; affected <= 10.0.2.201).

## References
- [CVE-2026-149214](https://www.cve.org/CVERecord?id=CVE-2026-149214) (assigned by the VulnCheck CNA)
- GitHub Security Advisory: [GHSA-rwg2-ffq3-x3wx](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-rwg2-ffq3-x3wx)
- Vendor issue (code path + fix): [zipgenius/zgx_console#4](https://github.com/zipgenius/zgx_console/issues/4)
- [ZipGenius X Console source](https://github.com/zipgenius/zgx_console)
- [ZipGenius](https://www.zipgenius.it/)
- Related (desktop app): [GHSA-jh2j-2hfh-3c56](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-jh2j-2hfh-3c56)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
