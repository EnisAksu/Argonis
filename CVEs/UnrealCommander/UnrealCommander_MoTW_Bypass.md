# Unreal Commander Mark-of-the-Web (MoTW) Bypass Vulnerability

> CVE: [CVE-2026-163790](https://www.cve.org/CVERecord?id=CVE-2026-163790) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-5v5p-2pr3-52v4) · **Fixed in 4.21 beta 22 (build 1761)** (2026-12-29) · Vendor notified: **2026-12-17** (Max Diesel) · Published: **2027-01-01**

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Unreal Commander** (a free dual-pane file manager with built-in archive handling, by Max Diesel; tested on versions **3.5.7.1497** and **4.2.1.1705** (4.21 beta 21), Windows 11 x64). When extracting an archive that was downloaded from the Internet, Unreal Commander does not propagate the Mark-of-the-Web (`Zone.Identifier` alternate data stream, `ZoneId=3`) from the source archive to the files it writes. Extracted files therefore appear to be local, trusted files, and malicious scripts or executables can run without triggering Windows security dialogs.

## Vulnerability Description
When an archive downloaded from the Internet (and therefore tagged by Windows with a `Zone.Identifier` alternate data stream, `ZoneId=3`) is extracted with Unreal Commander, the extracted files are written **without** a `Zone.Identifier` stream. The Internet-zone tag on the archive is not inherited by its contents, so `.EXE`, `.BAT`, `.CMD`, `.JS`, `.VBS` or `.HTA` files run as if they were local, trusted files — bypassing Windows SmartScreen, the "Open File — Security Warning" prompt, Office Protected View and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates an archive containing a malicious script or executable.
2. The archive is distributed (e.g., via phishing or a public link).
3. Victim downloads it. Windows automatically tags the archive with MoTW (`ZoneId=3`).
4. Victim extracts the archive using **Unreal Commander**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## Proof of Concept / Test Evidence
Source archive `poc.zip` carrying `ZoneId=3`, containing a single `bypass.bat`:

```powershell
Get-Content ".\poc.zip" -Stream Zone.Identifier   # [ZoneTransfer] / ZoneId=3
# Extract poc.zip with Unreal Commander, then inspect the extracted file:
Get-Item ".\bypass.bat" -Stream Zone.Identifier    # Could not open ... Zone.Identifier (absent)
```

| Step | Zone.Identifier |
|---|---|
| Source archive `poc.zip` | PRESENT (`ZoneId=3`) |
| Unreal Commander extract → `bypass.bat` | **MISSING** |
| Control: Windows Explorer extract → `bypass.bat` | PRESENT (`ZoneId=3`) |

Verified on **Unreal Commander 3.5.7.1497** (stable) and **4.2.1.1705** (4.21 beta 21, x64), Windows 11 x64, with the same result. The extracted `bypass.bat` carried only a `:$DATA` stream — no `Zone.Identifier`.

**Fix verified** on 4.21 beta 22 (build 1761, x64), Windows 11 x64: `bypass.bat` carried `ZoneId=3`, both with the Unpack command (Alt+F9) and when copied out of the opened archive (F5). Tested with a ZIP archive.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Product:** Unreal Commander (file manager)
- **Vendor:** Max Diesel
- **Website:** https://x-diesel.com/
- **Version tested:** affected: **3.5.7.1497** (stable) and **4.2.1.1705** (4.21 beta 21, build 1705); fixed: **4.2.1.1761** (4.21 beta 22, build 1761)
- **Affected versions:** `< 4.21 build 1761` (VulnCheck); the two versions above were tested, other versions were not
- **Fixed version:** **4.21 beta 22 (build 1761)**, released 2026-12-29

## Impact
- **Bypasses SmartScreen and the Open-File security warning**
- **Enables execution of untrusted scripts and executables**
- **May lead to malware execution in the context of the current user**

## Solution
Update to **4.21 beta 22 (build 1761)** or later, available from the [vendor's website](https://x-diesel.com/). Users who stay on an older version should extract downloaded archives with Windows Explorer, which keeps the mark.

## Suggested Remediation
When extracting an archive that carries a `Zone.Identifier` stream, write a `Zone.Identifier` (`ZoneId=3`, and optionally the originating host/referrer) to each extracted file on Windows, matching Windows Explorer and compliant archivers.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2026-12-17** – Finding verified (Unreal Commander 3.5.7.1497, Windows 11 x64) by Enis Aksu. Source archive carried `ZoneId=3`; the Unreal Commander-extracted file had no `Zone.Identifier`, while a Windows Explorer control extraction preserved it. Write-up prepared.
- **2026-12-17** – **Vendor notified** by email to Max Diesel, requesting confirmation of the vulnerability. CVE assignment was pending at the time; public disclosure planned for the first hours of January 2027.
- **2026-12-17** – **Vendor confirmed.** Max Diesel replied: *"You are right, the `Zone.Identifier` is indeed not set to executable files when an archive downloaded from the internet is extracted. Thank you for reporting this problem, it will be fixed in the next update."* Vulnerability acknowledged; fix planned for the next release.
- **2026-12-28** – Retested with 4.21 beta 21 (build 1705, x64): `bypass.bat` had no `Zone.Identifier`, so this version is affected too.
- **2026-12-28** – **Vendor announced the fix** for version 4.21, build 1761, expected within the next couple of weeks.
- **2026-12-29** – **Vendor released the fix** in 4.21 beta 22 (build 1761). The release notes state that the MoTW tag is now also applied to extracted files. Retested the same day: fixed.
- **2027-01-01** – Published in this repository.

## References
- [Unreal Commander](https://x-diesel.com/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
