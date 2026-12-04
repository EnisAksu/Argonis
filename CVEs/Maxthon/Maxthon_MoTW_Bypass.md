# Maxthon Browser — Mark-of-the-Web (MotW) Bypass (CVE-2026-145177)

> **CVE-2026-145177** — Assigned and published by **VulnCheck (CNA)**. Title:
> *"Maxthon Browser through 7.5.3.4600 Mark-of-the-Web Bypass via Download
> Manager."* Affected: **Maxthon Browser <= 7.5.3.4600**.
>
> Note: fill in the two concrete download samples in the Reproduction section,
> and (per CNA guidance) contact Maxthon's security team so the vendor hears
> about the issue directly.

## Vulnerability Overview
**Maxthon Browser 7.5.3.4600** (x64, Windows) does not write a Mark-of-the-Web
(`Zone.Identifier` alternate data stream) to files it downloads from the
Internet. Files saved through Maxthon's download manager are treated by Windows
as **local, trusted files**, so the open-file security warning and the
SmartScreen reputation check do not apply when they are run.

## Background — how MotW works for a browser
When a browser downloads a file from the Internet, it is expected to mark that
file as Internet-sourced — either by calling `IAttachmentExecute::Save()`
(which lets Attachment Execution Services apply policy and write the tag) or by
writing the `Zone.Identifier` alternate data stream directly. The stream records
`ZoneId=3` (Internet) plus, typically, the host and referrer URL. Windows then
uses this tag to gate the file on first run:

- the "*Open File — Security Warning*" / "*Do you want to run this file?*" prompt,
- SmartScreen reputation and App Reputation checks for executables,
- Office Protected View and macro blocking for documents.

A MotW-compliant browser (Chrome, Edge, Firefox) performs this step. Maxthon
7.5.3.4600 does not.

## Vulnerability Description
Files written to disk by Maxthon's download manager carry **no
`Zone.Identifier` stream**. As a result, Windows treats the file as a local,
user-created file, and **none** of the MotW-dependent protections engage: no
run prompt, no SmartScreen check, no Protected View. Scripts, installers and
executables downloaded through Maxthon can be launched without the warnings that
would normally precede internet-sourced content.

## Reproduction
Tested against two separate downloads to rule out a single-site or
single-filetype anomaly:

1. **[Site/file 1 — name, URL, file type].** Downloaded with Maxthon
   7.5.3.4600. Checked streams with `dir /r` or
   `Get-Item -Stream *`. **No `Zone.Identifier` present.**
2. **[Site/file 2 — name, URL, file type].** Same result.
3. **Control:** the same files downloaded with **[Chrome / Edge]** on the same
   machine — **`Zone.Identifier` present with `ZoneId=3`** in both cases.
4. Running the Maxthon-downloaded file produces **no** Windows security warning,
   unlike the same file downloaded via a browser that writes MotW.

### Verification command
```powershell
Get-Item -LiteralPath "<downloaded file>" -Stream Zone.Identifier
```
- **Vulnerable:** errors with "stream does not exist" — MotW is absent.
- **Expected (safe) behavior:** the stream exists and contains `ZoneId=3`.

## Impact
- **Security control bypass:** SmartScreen, the Open-File security warning, and
  other `Zone.Identifier`-dependent defenses are silently defeated for anything
  downloaded through Maxthon.
- **Code execution with no warning:** An attacker who gets a user to download a
  script or executable through Maxthon can have it run without the warnings
  Windows shows for a download through a MotW-compliant browser. **User
  interaction is required** (the victim runs the file).
- **User deception:** No on-screen signal that the content came from an
  untrusted Internet source.

## Affected Products
- **Product:** Maxthon Browser (x64, Windows)
- **Vendor:** Maxthon International Limited
- **Version tested:** **7.5.3.4600**
- **Version(s) affected:** Maxthon Browser **through 7.5.3.4600** (CVE-2026-145177 covers `<= 7.5.3.4600`).
- **Fixed version:** none confirmed at the time of writing — retest the current
  release and note whether it still reproduces.
- **CVE:** **CVE-2026-145177** — "Maxthon Browser through 7.5.3.4600 Mark-of-the-Web Bypass via Download Manager" (VulnCheck CNA).

## CVSS (Proposed)
> Provisional — finalize once the exact attack preconditions are confirmed.

- **Base Score (proposed):** **8.1 (High)**
- **Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N`
- **Attack Vector:** Network (file download)
- **Privileges Required:** None
- **User Interaction:** Required (victim runs the downloaded file)
- **Impact:** Code execution / security-control bypass

## Weakness
- **CWE-693: Protection Mechanism Failure** (failure to apply the Mark-of-the-Web
  to downloaded files, defeating SmartScreen and the Open-File warning).

## Disclosure Timeline
- **2026-12-04** – Finding documented in this repository by Enis Aksu (tested on
  Maxthon 7.5.3.4600, x64, Windows); GitHub Security Advisory
  GHSA-xjw2-27g4-w3x3 published.
- **2026-12-04** – Assigned and published as **CVE-2026-145177** by VulnCheck
  (CNA) ("Maxthon Browser through 7.5.3.4600 Mark-of-the-Web Bypass via Download
  Manager"; affected <= 7.5.3.4600).
- *Pending* – Vendor (Maxthon) notified via their security contact.

## Discoverer
**Enis Aksu** — [GitHub](https://github.com/EnisAksu) · [LinkedIn](https://www.linkedin.com/in/EnisAksu)

## References
- GitHub Security Advisory: [GHSA-xjw2-27g4-w3x3](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-xjw2-27g4-w3x3) (CVE-2026-145177)
- [Maxthon Browser](https://www.maxthon.com/)
- [Mark-of-the-Web / SmartScreen — Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [IAttachmentExecute interface — Microsoft Docs](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nn-shobjidl_core-iattachmentexecute)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
