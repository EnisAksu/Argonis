# Internet Download Manager (IDM) Mark-of-the-Web (MoTW) Bypass Leading to Execution (CVE-2025-71477)

> **CVE-2025-71477** — Assigned and published. Title: *"Tonec Internet Download
> Manager through 6.42 Build 32 Mark-of-the-Web Bypass."* Affected: **Internet
> Download Manager <= 6.42 Build 32.**

## Vulnerability Overview
A high-severity vulnerability has been identified in **Internet Download Manager (IDM) v6.42 Build 32** for Windows, in which downloaded files **do not retain the Mark-of-the-Web (MoTW)** alternate data stream. This causes Windows to treat such files as trusted, **bypassing SmartScreen protections and other MoTW-dependent defenses**, allowing execution of malicious content without user warnings.

## Vulnerability Description
When a file is downloaded via a modern browser (e.g., Chrome or Edge), it is tagged with a **Zone.Identifier** stream — known as **Mark-of-the-Web (MoTW)** — which causes Windows and Microsoft Defender to treat the file as untrusted. This enables protections such as:

- Blocking or warning on execution (SmartScreen)
- Office macro blocking
- Defender behavior-based detections

**IDM bypasses this mechanism entirely.** Files downloaded through IDM do not carry the MoTW, and are **treated as local, trusted files** — causing **Windows security mechanisms to be bypassed silently**.

## Impact
A file downloaded using IDM will execute **without triggering SmartScreen** or other MoTW-based defenses. This can lead to:

- **Silent code execution**
- **Credential theft or registry hive dumping**
- **Complete bypass of Microsoft Defender’s protection model**

### **What Happened**

- **Blocked by SmartScreen**: When downloaded via **Chrome**, **SmartScreen** blocked the `.bat` file.
- **Executed Immediately via IDM**: When downloaded via **IDM**, the file executed immediately and attempted to dump registry hives (`HKLM\SAM`).
- **No SmartScreen Warning**: The file downloaded via IDM **did not trigger SmartScreen**, demonstrating that it was trusted by the system, as the MoTW flag was absent.

## **Affected Products**

- **Product**: Internet Download Manager (IDM)
- **Version(s) Affected**: **through v6.42 Build 32** (latest at the time of discovery); CVE-2025-71477 covers Internet Download Manager **<= 6.42 Build 32**
- **Patched Version(s)**: _None at the time of discovery_
- **CVE**: **CVE-2025-71477** — "Tonec Internet Download Manager through 6.42 Build 32 Mark-of-the-Web Bypass"

## **CVSS (Proposed)**

- **Base Score**: **8.1** (High)
- **Vector String**:  
  `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N`
- **Attack Vector**: **Network (file download)**
- **Privileges Required**: **None**
- **User Interaction**: **Required** (user runs file)
- **Impact**: **Code Execution**, **Credential Access**

## **Exploitation Flow**

1. Attacker hosts `.bat` payload on server.
2. Victim downloads the payload via **IDM** (no MoTW).
3. The file is run — no SmartScreen warning is shown.
4. **Registry dump** is attempted (`reg save HKLM\SAM C:\securitybypass.save`).

## **Discoverer**

**Enis Aksu**  
[GitHub](https://github.com/EnisAksu)  
[LinkedIn](https://www.linkedin.com/in/EnisAksu)

## Disclosure Timeline
- **2025-04-20** – Publicly disclosed in this repository by Enis Aksu.
- **2025** – CVE requested via the former MITRE CVE web form; no status update or CVE ID was received.
- **2026-11-29** – CVE ID and publication requested from MITRE CNA-LR via the new CVE Request Form (CAN-2026-2045943).
- **2026-12-03** – Assigned and published as **CVE-2025-71477** ("Tonec Internet Download Manager through 6.42 Build 32 Mark-of-the-Web Bypass").

## **References**

- [Internet Download Manager (IDM)
- [Mark-of-the-Web - Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1564.004 – NTFS File Attributes](https://attack.mitre.org/techniques/T1564/004/)
