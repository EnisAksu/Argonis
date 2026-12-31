# CVEs — Enis Aksu by [Cybereinforce](https://Cybereinforce.com/)

Vulnerability research by **Enis Aksu** ([GitHub](https://github.com/EnisAksu) · [LinkedIn](https://www.linkedin.com/in/EnisAksu/)), with full write-ups in this directory. Most findings are **Mark-of-the-Web (MotW) / Gatekeeper bypasses** — tools that fail to propagate the Internet zone tag to files they write, defeating SmartScreen and the Windows "Open File — Security Warning" (and Gatekeeper on macOS).

CVE counts and rankings are also tracked on the [Cybereinforce CVE Hall of Fame](https://cybereinforce.com/community/cve-hall-of-fame/u/EnisAksu).

---

## Published — CVE assigned (12)

| Product | CVE ID | Class | Write-up |
|---|---|---|---|
| ZipGenius X (desktop app) | [CVE-2026-159186](https://nvd.nist.gov/vuln/detail/CVE-2026-159186) | MotW bypass (archive extraction) | [write-up](ZipGenius/ZipGenius_MoTW_Bypass.md) |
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

## Pending — CVE requests and assignments (29)

| Product | Status | Write-up |
|---|---|---|
| PowerArchiver | Found and first disclosed by Enis Aksu ([GHSA-47hw-rv92-hv2q](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-47hw-rv92-hv2q)), but **CVE-2025-50329** was published by MITRE crediting a third party, with no credit or GitHub link to Enis — **awaiting credit correction** before it can be claimed | [write-up](PowerArchiver/PowerArchiever%20Mark-of-the-Web%20Bypass%20Vulnerability.md) |
| Express ZIP | Independently found and disclosed by Enis Aksu ([GHSA-g89p-v636-q8r5](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-g89p-v636-q8r5)), but **[CVE-2025-44089](https://nvd.nist.gov/vuln/detail/CVE-2025-44089)** is credited to another reporter, not Enis — **awaiting credit correction** before it can be claimed | [write-up](Express%20ZIP/Express_ZIP_MoTW_Bypass.md) |
| WinRAR (WIM extraction) | CVE requested | [write-up](Winrar/CVE-WinRAR-MoTW-WIM.md) |
| WinRAR (TAR extraction) | CVE requested | [write-up](Winrar/CVE-WinRAR-MoTW-TAR.md) |
| Telegram Desktop | CVE requested | [write-up](Telegram/Telegram%20Mark-of-the-Web%20Bypass%20Vulnerability.md) |
| Telegram (RCE) | CVE requested | [write-up](Telegram/Telegram%20RCE%20Vulnerability.md) |
| CAM UnZip 2025 | CVE requested | [write-up](Cam%20Unzip/CAM_UnZip_MoTW_Bypass.md) |
| TUGZip | Verified (3.5.0.0); vendor notified 2026-12-16 (by email); CVE pending; published 2027-01-01 | [write-up](TUGZip/TUGZip_MoTW_Bypass.md) |
| KDE Ark (Windows) | Verified (26.12.0); vendor notified 2026-12-16, vendor is aware and has no plans to change it (2026-12-27); CVE pending; published 2027-01-01 | [write-up](Ark/Ark_MoTW_Bypass.md) |
| 360 Zip | Verified (1.0.0.1041); vendor notified 2026-12-16, no response; CVE pending; published 2027-01-01 | [write-up](360Zip/360Zip_MoTW_Bypass.md) |
| ExtractNow | Verified (4.8.3.0); vendor notified 2026-12-16, author replied EOL / won't-fix; CVE pending; published 2027-01-01 | [write-up](ExtractNow/ExtractNow_MoTW_Bypass.md) |
| Cram | Verified (2.0.1, 2.0.0 and 1.3.2); reported to maintainer via private advisory on 2026-12-16; CVE pending; **fixed in 2.0.2** (2026-12-29); published 2027-01-01 | [write-up](Cram/Cram_MoTW_Bypass.md) |
| Cram for macOS | Verified by source review (1.0.0 to 1.3.2); quarantine attribute not propagated on extraction; found and **fixed by the vendor in 2.0.0** (2026-11-27); CVE pending; published 2027-01-01; credit: Enis Aksu (@EnisAksu) and Ulysses Horkan (@lukr54) | [write-up](Cram-macOS/Cram_macOS_Quarantine_Bypass.md) |
| ouch | Verified (0.8.3); vendor notified 2026-12-16 (private GitHub advisory, ouch-org/ouch); CVE pending; published 2027-01-01 | [write-up](ouch/ouch_MoTW_Bypass.md) |
| arc (mholt/archiver) | Verified (3.5.0); repository archived 2024-11-19; vendor notified by email 2026-12-27; CVE pending; published 2027-01-01 | [write-up](arc/arc_MoTW_Bypass.md) |
| Double Commander | Verified (1.2.12); vendor notified 2026-12-16 (private GitHub advisory, doublecmd/doublecmd); **fixed in 1.2.13** (2026-12-26, confirmed); CVE pending; published 2027-01-01 | [write-up](DoubleCommander/DoubleCommander_MoTW_Bypass.md) |
| PowerISO | Verified (9.5, 2026-09-20); vendor notified 2026-12-17; CVE pending; published 2027-01-01 | [write-up](PowerISO/PowerISO_MoTW_Bypass.md) |
| Files (files-community) | Verified (4.4.0); reported via private GitHub advisory on 2026-12-17; vendor merged a fix on 2026-12-28, not released yet; CVE pending; published 2027-01-01 | [write-up](Files/Files_MoTW_Bypass.md) |
| WinArchiver | Verified (6.3.0.0); same vendor as PowerISO (Power Software Ltd); vendor notified 2026-12-17; CVE pending; published 2027-01-01 | [write-up](WinArchiver/WinArchiver_MoTW_Bypass.md) |
| UltraISO | Verified (9.76, EZB Systems); MotW not propagated when extracting from a downloaded ISO (tested with ISO container — doesn't open ZIP); vendor notified 2026-12-17; CVE pending; published 2027-01-01 | [write-up](UltraISO/UltraISO_MoTW_Bypass.md) |
| Directory Opus | Verified (13.26.0.0, GP Software); MotW not propagated on archive extraction; vendor notified 2026-12-17, vendor is aware and has no plans to change it (2026-12-27); CVE pending; published 2027-01-01 | [write-up](DirectoryOpus/DirectoryOpus_MoTW_Bypass.md) |
| Multi Commander | Verified (16.6.0.3245, Mathias Svensson); MotW not propagated on archive extraction; vendor notified 2026-12-17; CVE pending; published 2027-01-01 | [write-up](MultiCommander/MultiCommander_MoTW_Bypass.md) |
| Altap Salamander | Verified (4.0 x64, Altap / Open Salamander); reported via private GitHub advisory on 2026-12-17; CVE pending; published 2027-01-01 | [write-up](AltapSalamander/AltapSalamander_MoTW_Bypass.md) |
| muCommander | Verified (1.6.2, open source); reported on 2026-12-17 in public issue [#1546](https://github.com/mucommander/mucommander/issues/1546) (no private channel at that time), moved to private advisory on 2026-12-29; CVE pending; published 2027-01-01 | [write-up](muCommander/muCommander_MoTW_Bypass.md) |
| fman | Verified (1.7.5 and 1.7.3, Michael Herrmann); reported via private GitHub advisory on 2026-12-17; CVE pending; published 2027-01-01 | [write-up](fman/fman_MoTW_Bypass.md) |
| Sigma File Manager | Verified (2.3.0, Aleksey Hoffman); reported via GitHub advisory [GHSA-w929-3rg3-m6g7](https://github.com/aleksey-hoffman/sigma-file-manager/security/advisories/GHSA-w929-3rg3-m6g7) on 2026-12-17; vendor confirmed; **fixed in 2.4.0** (2026-12-29); advisory published by the vendor the same day; CVE pending; published 2027-01-01 | [write-up](SigmaFileManager/SigmaFileManager_MoTW_Bypass.md) |
| Far Manager | Verified (3.0.6767 and 3.0.6699 x64, Far Group); reported via private GitHub advisory on 2026-12-17, maintainer is aware and considers it a feature request (2026-12-18); CVE pending; published 2027-01-01 | [write-up](FarManager/FarManager_MoTW_Bypass.md) |
| WinNc | Verified (11.7.0.0 x64, Dunes Multimedia); MotW not propagated on archive extraction; vendor notified 2026-12-17; CVE pending; published 2027-01-01 | [write-up](WinNc/WinNc_MoTW_Bypass.md) |
| Unreal Commander | Verified (3.5.7.1497 and 4.2.1.1705, Max Diesel); MotW not propagated on archive extraction; fixed in 4.21 beta 22 (build 1761), verified; vendor notified 2026-12-17; CVE pending; published 2027-01-01 | [write-up](UnrealCommander/UnrealCommander_MoTW_Bypass.md) |

---

## Not assigned — rejected or withdrawn (2)

| Product | Status | Write-up |
|---|---|---|
| Google Drive for Desktop | Reported to Google; rejected as a duplicate (no public CVE) | [write-up](Google%20Drive/GDrive_MoTW_Vuln.md) |
| 7-Zip | Withdrawn — default behavior is by design, not a vulnerability (genuine 7-Zip MotW issues are CVE-2025-0411 / CVE-2026-58052, by others) | [write-up](7Zip/CVE-7Zip-MoTW-Bypass.md) |

---

*This index is maintained by hand. When a pending request receives its CVE ID, move the row up to the Published table and update the write-up's title.*
