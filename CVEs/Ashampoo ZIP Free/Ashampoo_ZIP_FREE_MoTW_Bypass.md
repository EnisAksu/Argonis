# Ashampoo ZIP FREE Mark-of-the-Web (MoTW) Bypass Vulnerability (CVE-2025-71503)

> CVE: [CVE-2025-71503](https://www.cve.org/CVERecord?id=CVE-2025-71503) · GitHub Security Advisory: [GHSA-3j48-9wg5-q584](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-3j48-9wg5-q584) · VulnCheck advisory: [Ashampoo ZIP FREE 1.0.7 Mark-of-the-Web Bypass](https://www.vulncheck.com/advisories/ashampoo-zip-free-1.0.7-mark-of-the-web-bypass) · **Fixed** in the ZIP FREE installer released 2026-12-15 (version number unchanged at 1.0.7)

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Ashampoo ZIP FREE** (tested on version **1.0.7**), which allows attackers to bypass Windows security warnings by removing the MoTW from extracted files. This flaw makes extracted files appear trusted, enabling potential execution of malicious scripts without triggering security dialogs.

## Vulnerability Description
When a malicious ZIP archive is downloaded from the internet and extracted with Ashampoo ZIP FREE, the files inside lose their Mark-of-the-Web metadata. This enables `.BAT`, `.CMD`, `.JS`, or `.HTA` scripts to execute as if they were from a trusted local source, bypassing protections like Windows SmartScreen and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates a `.ZIP` file containing a malicious script (e.g., `.bat`).
2. The archive is distributed (e.g., via phishing, public link).
3. Victim downloads it — the file is automatically tagged with MoTW by Windows.
4. Victim extracts the archive using **Ashampoo ZIP FREE**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## CVSS Score
**CNA scores (VulnCheck, CVE record):** CVSS v4.0 **4.8 – Medium** (`CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:P/VC:N/VI:L/VA:N/SC:N/SI:N/SA:N`); CVSS v3.1 **3.3 – Low** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:L/A:N`)

**Researcher's original assessment — CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)  
- **Attack Vector**: Local  
- **Attack Complexity**: Low  
- **Privileges Required**: None  
- **User Interaction**: Required  
- **Impact**: Code Execution

CWEs:
- CWE-668 – Exposure of Resource to Wrong Sphere  
- CWE-693 – Protection Mechanism Failure  

## Affected Products
- **Ashampoo ZIP FREE** <= 1.0.7, builds released before 2026-12-15 (Windows)
- **Fixed:** the ZIP FREE installer released 2026-12-15 (still labelled 1.0.7 — check the installer date, not the version number)

## Impact
- **Bypasses SmartScreen warnings**
- **Enables execution of untrusted scripts**
- **May lead to malware execution or privilege escalation via user trickery**

## Exploitation Example
1. Compress a `.bat` or `.cmd` payload into a `.zip`.
2. Host the ZIP file online.
3. Have the user download and extract it using Ashampoo ZIP FREE.
4. Extracted script runs without SmartScreen warning.

## Discoverer
**Enis Aksu**  
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2025-07-27** – Publicly disclosed in this repository by Enis Aksu.
- **2025** – CVE requested via the former MITRE CVE web form (CVE Request 1901044); no CVE ID was assigned.
- **2025-10-17** – Published as GitHub Security Advisory [GHSA-3j48-9wg5-q584](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-3j48-9wg5-q584).
- **2026-11-29** – CVE ID and publication requested from MITRE CNA-LR via the new CVE Request Form (CAN-2026-2045940).
- **2026-12-03** – The VulnCheck CNA took the finding into its coordinated-disclosure process and contacted Ashampoo; the MITRE CNA-LR request was withdrawn so the issue would not receive two IDs.
- **2026-12-15** – Ashampoo shipped the fix in a new ZIP FREE installer, without changing the 1.0.7 version number (confirmed by Ashampoo to VulnCheck).
- **2026-12-17** – **CVE-2025-71503** assigned and published by the VulnCheck CNA ("Ashampoo ZIP FREE 1.0.7 Mark-of-the-Web Bypass"; affected <= 1.0.7, builds released before 2026-12-15), crediting Enis Aksu as finder.

## References
- [CVE-2025-71503](https://www.cve.org/CVERecord?id=CVE-2025-71503) (assigned by the VulnCheck CNA)
- GitHub Security Advisory: [GHSA-3j48-9wg5-q584](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-3j48-9wg5-q584)
- [VulnCheck advisory: Ashampoo ZIP FREE 1.0.7 Mark-of-the-Web Bypass](https://www.vulncheck.com/advisories/ashampoo-zip-free-1.0.7-mark-of-the-web-bypass)
- [Ashampoo ZIP FREE](https://www.ashampoo.com/en-us/zip-free)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
