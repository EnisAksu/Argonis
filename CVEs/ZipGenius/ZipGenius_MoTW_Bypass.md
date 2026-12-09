# ZipGenius Mark-of-the-Web (MoTW) Bypass Vulnerability (CVE requested)

> GitHub Security Advisory: [GHSA-jh2j-2hfh-3c56](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-jh2j-2hfh-3c56)

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **ZipGenius** (tested on version **10.0.5.0**, Windows), which allows attackers to bypass Windows security warnings because ZipGenius does not propagate the MoTW from a downloaded archive to the files it extracts. The extracted files appear trusted, enabling execution of malicious scripts and executables without triggering security dialogs.

## Vulnerability Description
When a ZIP archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with ZipGenius, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents. As a result, `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files from the archive run as if they were local, trusted files, bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates a `.ZIP` file containing a malicious script or executable (e.g., `.bat`).
2. The archive is distributed (e.g., via phishing, a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW.
4. Victim extracts the archive using **ZipGenius**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Verification
```powershell
# On the downloaded archive: MoTW present
Get-Item -LiteralPath ".\payload.zip" -Stream Zone.Identifier
# On a file extracted by ZipGenius 10.0.5.0: stream is missing
Get-Item -LiteralPath ".\payload\payload.bat" -Stream Zone.Identifier
```
- **Vulnerable:** the second command errors with "stream does not exist": MoTW was not propagated.
- **Expected (safe) behavior:** the extracted file carries a `Zone.Identifier` stream with `ZoneId=3`.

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
- **Product:** ZipGenius (Windows)
- **Vendor:** M.So.Ft. (ZipGenius)
- **Version tested:** **10.0.5.0**
- **Affected versions:** **<= 10.0.5.0**
- **Fixed version:** none known at time of writing

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Exploitation Example
1. Compress a `.bat` or `.cmd` payload into a `.zip`.
2. Host the ZIP file online.
3. Have the user download and extract it using **ZipGenius**.
4. Extracted script runs without a SmartScreen or security warning.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-09** – Finding documented and publicly disclosed in this repository and as GitHub Security Advisory GHSA-jh2j-2hfh-3c56 by Enis Aksu (tested on ZipGenius 10.0.5.0, Windows).

## References
- [GHSA-jh2j-2hfh-3c56](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-jh2j-2hfh-3c56)
- [ZipGenius](https://www.zipgenius.it/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
