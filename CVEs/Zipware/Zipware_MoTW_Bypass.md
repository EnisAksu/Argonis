# Zipware Mark-of-the-Web (MoTW) Bypass Vulnerability (CVE-2025-71478)

> **CVE-2025-71478** — Assigned and published by **VulnCheck (CNA)**. Title: *"Zipware through 1.6 Mark-of-the-Web Bypass via Archive Extraction."* Affected: **Zipware <= 1.6**.
>
> GitHub Security Advisory: [GHSA-c7xm-86xw-ch6f](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-c7xm-86xw-ch6f)

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **Zipware** (tested on version **1.6**), which allows attackers to bypass Windows security warnings by removing the MoTW from extracted files. This flaw makes extracted files appear trusted, enabling potential execution of malicious scripts without triggering security dialogs.

## Vulnerability Description
When a malicious ZIP archive is downloaded from the internet and extracted with Zipware, the files inside lose their Mark-of-the-Web metadata. This enables `.BAT`, `.CMD`, `.JS`, or `.HTA` scripts to execute as if they were from a trusted local source, bypassing protections like Windows SmartScreen and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates a `.ZIP` file containing a malicious script (e.g., `.bat`).
2. The archive is distributed (e.g., via phishing, public link).
3. Victim downloads it. The file is automatically tagged with MoTW by Windows.
4. Victim extracts the archive using **Zipware**.
5. Extracted files **no longer carry MoTW** and can be executed without warnings.

## CVSS Score
**CVSS v3.1 Base Score**: **7.8 – High** (`CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`)
- **Attack Vector**: Local
- **Attack Complexity**: Low
- **Privileges Required**: None
- **User Interaction**: Required
- **Impact**: Code Execution

CWEs:
- CWE-693 – Protection Mechanism Failure
- CWE-668 – Exposure of Resource to Wrong Sphere

## Affected Products
- **Zipware** versions up to and including **1.6** (Windows)
- No fixed version available at the time of disclosure.
- **CVE:** **CVE-2025-71478** — "Zipware through 1.6 Mark-of-the-Web Bypass via Archive Extraction" (VulnCheck CNA).

## Impact
- **Bypasses SmartScreen warnings**
- **Enables execution of untrusted scripts**
- **May lead to malware execution in the context of the current user**

## Exploitation Example
1. Compress a `.bat` or `.cmd` payload into a `.zip`.
2. Host the ZIP file online.
3. Have the user download and extract it using **Zipware**.
4. Extracted script runs without SmartScreen warning.

## Discoverer
**Enis Aksu**
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2025-10-18** – Publicly disclosed as GitHub Security Advisory GHSA-c7xm-86xw-ch6f by Enis Aksu.
- **2026-11-29** – CVE ID and publication requested from MITRE CNA-LR (CAN-2026-2045947).
- **2026-12-03** – MITRE CNA-LR request CAN-2026-2045947 withdrawn (consolidating under VulnCheck).
- **2026-12-04** – Assigned and published as **CVE-2025-71478** by VulnCheck (CNA) ("Zipware through 1.6 Mark-of-the-Web Bypass via Archive Extraction").

## References
- [GHSA-c7xm-86xw-ch6f](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-c7xm-86xw-ch6f)
- [Zipware](https://www.zipware.org/)
- [Mark-of-the-Web / SmartScreen – Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
