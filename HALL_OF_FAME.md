# 🏆 Hall of Fame

Published CVEs discovered by **[Enis Aksu](https://github.com/EnisAksu)** and tracked in this repository.
Each entry is credited to the finder and links to its CVE record, GitHub Security Advisory, and full write-up.

## 2026 — Week of 2026-12-01

Five CVEs published this week (all assigned by the **VulnCheck** CNA, all crediting **Enis Aksu** as *finder*):

| # | CVE | Product | Class | CVSS | Advisory | Write-up |
|---|-----|---------|-------|------|----------|----------|
| 1 | [CVE-2026-142777](https://www.cve.org/CVERecord?id=CVE-2026-142777) | Free Download Manager (Windows) ≤ 6.26.2.6190 | MotW Bypass · CWE-693 | High | [GHSA-h2cf-mch3-hwjj](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-h2cf-mch3-hwjj) | [link](CVEs/Free%20Download%20Manager/CVE-2026-142777%20-%20Free%20Download%20Manager.md) |
| 2 | [CVE-2026-144215](https://www.cve.org/CVERecord?id=CVE-2026-144215) | Free Download Manager (macOS) < 6.27.0.6265 | Gatekeeper / Quarantine Bypass · CWE-693 | High | [GHSA-3hhv-p3rq-4vv7](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-3hhv-p3rq-4vv7) | [link](CVEs/Free%20Download%20Manager/FDM-macOS-Quarantine-Gatekeeper-Bypass.md) |
| 3 | [CVE-2026-145177](https://www.cve.org/CVERecord?id=CVE-2026-145177) | Maxthon Browser (Windows) ≤ 7.5.3.4600 | MotW Bypass via Download Manager · CWE-693 | Medium | [GHSA-xjw2-27g4-w3x3](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-xjw2-27g4-w3x3) | [link](CVEs/Maxthon/Maxthon_MoTW_Bypass.md) |
| 4 | [CVE-2025-71477](https://www.cve.org/CVERecord?id=CVE-2025-71477) | Internet Download Manager ≤ 6.42 Build 32 | MotW Bypass · CWE-693 | High | [GHSA-mh32-9746-7pm7](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-mh32-9746-7pm7) | [link](CVEs/Internet%20Download%20Manager/Internet%20Download%20Manager%20(IDM).md) |
| 5 | [CVE-2025-71478](https://www.cve.org/CVERecord?id=CVE-2025-71478) | Zipware ≤ 1.6 | MotW Bypass via Archive Extraction · CWE-693 | High | [GHSA-c7xm-86xw-ch6f](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-c7xm-86xw-ch6f) | [link](CVEs/Zipware/Zipware_MoTW_Bypass.md) |

### Details

**CVE-2026-142777 — Free Download Manager for Windows through 6.26.2.6190 Mark-of-the-Web Bypass**
FDM for Windows did not write the `Zone.Identifier` (MotW) stream to downloaded files, bypassing SmartScreen and the Open-File warning. Credited finder: Enis Aksu.

**CVE-2026-144215 — Free Download Manager for macOS before 6.27.0.6265 Gatekeeper Bypass via Missing Quarantine Attribute**
FDM for macOS did not apply the `com.apple.quarantine` attribute to downloads, defeating Gatekeeper / notarization checks. Fixed in 6.27.0.6265. Credited finder: Enis Aksu.

**CVE-2026-145177 — Maxthon Browser through 7.5.3.4600 Mark-of-the-Web Bypass via Download Manager**
Maxthon's download manager did not write `Zone.Identifier`, so downloads ran without SmartScreen / Open-File / Protected View gating. Credited finder: Enis Aksu.

**CVE-2025-71477 — Tonec Internet Download Manager through 6.42 Build 32 Mark-of-the-Web Bypass**
IDM did not apply MotW to downloaded files, bypassing SmartScreen and enabling silent execution. Credited finder: Enis Aksu.

**CVE-2025-71478 — Zipware through 1.6 Mark-of-the-Web Bypass via Archive Extraction**
Zipware dropped the MotW from files extracted out of a downloaded archive, so scripts/executables ran without security warnings. Credited finder: Enis Aksu.

---

*Finder credit for every entry: **Enis Aksu** — [GitHub](https://github.com/EnisAksu) · [LinkedIn](https://www.linkedin.com/in/EnisAksu/). Maintained in the [Argonis](https://github.com/EnisAksu/Argonis) repository.*
