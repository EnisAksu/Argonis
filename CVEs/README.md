# CVEs — Enis Aksu by [Cybereinforce](https://Cybereinforce.com/)

Vulnerability research by **Enis Aksu** ([GitHub](https://github.com/EnisAksu) · [LinkedIn](https://www.linkedin.com/in/EnisAksu/)), with full write-ups in this directory. Most findings are **Mark-of-the-Web (MotW) / Gatekeeper bypasses** — tools that fail to propagate the Internet zone tag to files they write, defeating SmartScreen and the Windows "Open File — Security Warning" (and Gatekeeper on macOS).

CVE counts and rankings are also tracked on the [Cybereinforce CVE Hall of Fame](https://cybereinforce.com/community/cve-hall-of-fame/u/EnisAksu).

---

## Published — CVE assigned (11)

| Product | CVE ID | Class | Write-up |
|---|---|---|---|
| Ashampoo ZIP FREE | [CVE-2025-71503](https://nvd.nist.gov/vuln/detail/CVE-2025-71503) | MotW bypass (archive extraction); fixed in 2026-12-15 installer | [write-up](Ashampoo%20ZIP%20Free/Ashampoo_ZIP_FREE_MoTW_Bypass.md) |
| ZipGenius X Console | [CVE-2026-149214](https://nvd.nist.gov/vuln/detail/CVE-2026-149214) | MotW bypass (archive extraction) | [write-up](ZipGenius%20X%20Console/ZipGenius_X_Console_MoTW_Bypass.md) |
| Cent Browser | [CVE-2026-147587](https://nvd.nist.gov/vuln/detail/CVE-2026-147587) | MotW bypass (download manager) | [write-up](Cent%20Browser/Cent_MoTW_Bypass.md) |
| Maxthon Browser | [CVE-2026-145177](https://nvd.nist.gov/vuln/detail/CVE-2026-145177) | MotW bypass | [write-up](Maxthon/Maxthon_MoTW_Bypass.md) |
| Free Download Manager (macOS) | [CVE-2026-144215](https://nvd.nist.gov/vuln/detail/CVE-2026-144215) | Quarantine / Gatekeeper bypass | [write-up](Free%20Download%20Manager/FDM-macOS-Quarantine-Gatekeeper-Bypass.md) |
| Free Download Manager (Windows) | [CVE-2026-142777](https://nvd.nist.gov/vuln/detail/CVE-2026-142777) | MotW bypass | [write-up](Free%20Download%20Manager/CVE-2026-142777%20-%20Free%20Download%20Manager.md) |
| Zipware | [CVE-2025-71478](https://nvd.nist.gov/vuln/detail/CVE-2025-71478) | MotW bypass | [write-up](Zipware/Zipware_MoTW_Bypass.md) |
| Internet Download Manager | [CVE-2025-71477](https://nvd.nist.gov/vuln/detail/CVE-2025-71477) | MotW bypass | [write-up](Internet%20Download%20Manager/Internet%20Download%20Manager%20(IDM).md) |
| IZArc | [CVE-2025-46652](https://nvd.nist.gov/vuln/detail/CVE-2025-46652) | MotW bypass | [write-up](IZArc/IZArc%20Mark-of-the-Web%20Bypass%20Vulnerability.md) |
| Bandizip | [CVE-2025-33027](https://nvd.nist.gov/vuln/detail/CVE-2025-33027) | MotW bypass | [write-up](Bandizip/CVE-2025-33027.md) |
| PeaZip | [CVE-2025-33026](https://nvd.nist.gov/vuln/detail/CVE-2025-33026) | MotW bypass | [write-up](PeaZip/CVE-2025-33026.md) |

---

## Pending — CVE requested / awaiting assignment (8)

| Product | Status | Write-up |
|---|---|---|
| PowerArchiver | Found and first disclosed by Enis Aksu ([GHSA-47hw-rv92-hv2q](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-47hw-rv92-hv2q)), but **CVE-2025-50329** was published by MITRE crediting a third party, with no credit or GitHub link to Enis — **awaiting credit correction** before it can be claimed | [write-up](PowerArchiver/PowerArchiever%20Mark-of-the-Web%20Bypass%20Vulnerability.md) |
| Express ZIP | Independently found and disclosed by Enis Aksu ([GHSA-g89p-v636-q8r5](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-g89p-v636-q8r5)), but **[CVE-2025-44089](https://nvd.nist.gov/vuln/detail/CVE-2025-44089)** is credited to another reporter, not Enis — **awaiting credit correction** before it can be claimed | [write-up](Express%20ZIP/Express_ZIP_MoTW_Bypass.md) |
| ZipGenius (desktop app) | GHSA filed ([GHSA-jh2j-2hfh-3c56](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-jh2j-2hfh-3c56)); submitted to VulnCheck CNA, CVE assignment pending | [write-up](ZipGenius/ZipGenius_MoTW_Bypass.md) |
| WinRAR (WIM extraction) | CVE requested | [write-up](Winrar/CVE-WinRAR-MoTW-WIM.md) |
| WinRAR (TAR extraction) | CVE requested | [write-up](Winrar/CVE-WinRAR-MoTW-TAR.md) |
| Telegram Desktop | CVE requested | [write-up](Telegram/Telegram%20Mark-of-the-Web%20Bypass%20Vulnerability.md) |
| Telegram (RCE) | CVE requested | [write-up](Telegram/Telegram%20RCE%20Vulnerability.md) |
| CAM UnZip 2025 | CVE requested | [write-up](Cam%20Unzip/CAM_UnZip_MoTW_Bypass.md) |

---

## Not assigned — rejected or withdrawn (2)

| Product | Status | Write-up |
|---|---|---|
| Google Drive for Desktop | Reported to Google; rejected as a duplicate (no public CVE) | [write-up](Google%20Drive/GDrive_MoTW_Vuln.md) |
| 7-Zip | Withdrawn — default behavior is by design, not a vulnerability (genuine 7-Zip MotW issues are CVE-2025-0411 / CVE-2026-58052, by others) | [write-up](7Zip/CVE-7Zip-MoTW-Bypass.md) |

---

*This index is maintained by hand. When a pending request receives its CVE ID, move the row up to the Published table and update the write-up's title.*
