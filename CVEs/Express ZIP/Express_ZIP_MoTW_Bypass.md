# Express ZIP Mark-of-the-Web (MoTW) Bypass Vulnerability (CVE-2025-44089)

> GitHub Security Advisory: [GHSA-g89p-v636-q8r5](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-g89p-v636-q8r5)

## Vulnerability Overview
A **Mark-of-the-Web (MoTW) Bypass Vulnerability** exists in **NCH Software Express ZIP** (tested on version **11.28**), which allows attackers to bypass Windows security warnings by removing the MoTW from extracted files. This flaw makes extracted files appear trusted, enabling potential execution of malicious scripts without triggering security dialogs.

## Vulnerability Description
When a malicious ZIP archive is downloaded from the internet and extracted with Express ZIP, the files inside lose their Mark-of-the-Web metadata. This enables `.BAT`, `.CMD`, `.JS`, or `.HTA` scripts to execute as if they were from a trusted local source, bypassing protections like Windows SmartScreen and other MoTW-dependent defenses.

## Exploitation Chain
1. Attacker creates a `.ZIP` file containing a malicious script (e.g., `.bat`).
2. The archive is distributed (e.g., via phishing, public link).
3. Victim downloads it. The file is automatically tagged with MoTW by Windows.
4. Victim extracts the archive using **Express ZIP**.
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
- **Express ZIP** versions up to and including **11.28** (tested; CVE-2025-44089 lists 11.29) (Windows)

## Impact
- **Bypasses SmartScreen warnings**
- **Enables execution of untrusted scripts**
- **May lead to malware execution in the context of the current user**

## Exploitation Example
1. Compress a `.bat` or `.cmd` payload into a `.zip`.
2. Host the ZIP file online.
3. Have the user download and extract it using **Express ZIP**.
4. Extracted script runs without SmartScreen warning.

## Discoverer
**Enis Aksu** (independent discovery)
[GitHub](https://github.com/EnisAksu) | [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## Disclosure Timeline
- **2025-04-22** – CVE-2025-44089 reserved by another researcher for the same issue.
- **2025-10-18** – Independently discovered and publicly disclosed as GitHub Security Advisory GHSA-g89p-v636-q8r5 by Enis Aksu.
- **2026-07-22** – CVE-2025-44089 published.
- **2026-11-29** – Requested that MITRE add this advisory as a reference to CVE-2025-44089.

## References
- [CVE-2025-44089](https://www.cve.org/CVERecord?id=CVE-2025-44089)
- [GHSA-g89p-v636-q8r5](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-g89p-v636-q8r5)
- [Express ZIP – NCH Software](https://www.nchsoftware.com/zip/index.html)
