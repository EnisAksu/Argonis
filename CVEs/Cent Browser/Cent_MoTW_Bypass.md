# CVE-2026-147587 — Cent Browser Mark-of-the-Web (MotW) Bypass via Download Manager

> **Status:** Published. Assigned **CVE-2026-147587** by the VulnCheck CNA.
> Fixed by the vendor in **Cent Browser 5.3.1184.69** (2026-12-07). Tracked as
> GitHub Security Advisory **GHSA-p38g-9cq6-9xqg**. The vanilla-Chromium
> side-by-side control has been confirmed (see below). Optionally fill in the two
> concrete download samples in the Reproduction section.

## Vulnerability Overview
**Cent Browser 5.3.1184.68 (64-bit, Chromium 150.0.7871.250)** does not write a
Mark-of-the-Web (`Zone.Identifier` alternate data stream) to files downloaded
through its download manager. Files saved this way are treated by Windows as
**local, trusted files**, so the Open-File security warning and the SmartScreen
reputation check do not appear when they are run.

## Vulnerability Description
When a browser downloads a file from the Internet, it is expected to tag the
file as Internet-sourced by writing the `Zone.Identifier` stream (`ZoneId=3`
plus host/referrer), so Windows can gate it on first run (the "*Open File —
Security Warning*" prompt, SmartScreen, Office Protected View). Cent Browser
5.3.1184.68 does not perform this step: a file downloaded through Cent Browser
lacks the stream entirely, so none of the MotW-dependent protections apply.

### Relationship to the Chromium Downloads MotW issue
Cent Browser is a Chromium fork. Chromium itself had a comparable Downloads MotW
bypass, **CVE-2025-12905**, fixed in **Chromium 140.0.7339.80**. Cent Browser
5.3.1184.68 is built on **Chromium 150.0.7871.250** — well past that fix — yet
the issue still reproduces, indicating this is either a **regression introduced
by one of Cent Browser's own patches** or a **separate gap in its download
handling**, rather than an inherited, already-patched Chromium bug.

**Confirmed control:** The same downloads performed with **vanilla Chromium /
Chrome on the same build base** write the `Zone.Identifier` stream correctly, so
the missing MotW is **specific to Cent Browser**, not inherited Chromium
behavior.

## Reproduction
1. **[Site/file 1 — name, URL, file type].** Downloaded with Cent Browser
   5.3.1184.68. Checked streams with `dir /r` or `Get-Item -Stream *`.
   **No `Zone.Identifier` present.**
2. **[Site/file 2 — name, URL, file type].** Same result.
3. **Control:** the same files downloaded with **vanilla Chromium / Chrome** on
   the same machine / build base — **`Zone.Identifier` present with `ZoneId=3`**
   (confirmed).
4. Running the Cent-Browser-downloaded file produces **no** Windows security
   warning, unlike the same file downloaded via Chromium / Chrome.

### Verification command
```powershell
Get-Item -LiteralPath "<downloaded file>" -Stream Zone.Identifier
```
- **Vulnerable:** errors with "stream does not exist" — MotW is absent.
- **Expected (safe) behavior:** the stream exists and contains `ZoneId=3`.

## Impact
- **Security control bypass:** SmartScreen, the Open-File security warning, and
  other `Zone.Identifier`-dependent defenses are silently defeated for anything
  downloaded through Cent Browser.
- **Code execution with no warning:** An attacker who gets a user to download a
  script or executable through Cent Browser can have it run without the warnings
  Windows would show for the same download via unmodified Chromium. **User
  interaction is required** (the victim runs the file).
- **User deception:** No on-screen signal that the content came from an
  untrusted Internet source.

## Affected Products
- **Product:** Cent Browser (64-bit, Windows)
- **Vendor/Project:** Cent Studio (Cent Browser)
- **Version tested:** **5.3.1184.68 (64-bit)**, Chromium **150.0.7871.250**
- **Affected versions:** **< 5.3.1184.69**
- **Fixed version:** **5.3.1184.69** (released 2026-12-07)

## CVSS
- **Base Score:** **8.1 (High)**
- **Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N`
- **Attack Vector:** Network (file download)
- **Privileges Required:** None
- **User Interaction:** Required (victim runs the downloaded file)
- **Impact:** Code execution / security-control bypass

## Weakness
- **CWE-693: Protection Mechanism Failure** (failure to apply the Mark-of-the-Web
  to downloaded files, defeating SmartScreen and the Open-File warning).

## Vendor Contact
- Reported to **Cent Studio** (Cent Browser) via their official support channel.
- Vendor fixed the issue in **Cent Browser 5.3.1184.69** (2026-12-07).

## Disclosure Timeline
- **2026-12-05** – Finding documented in this repository by Enis Aksu (tested on
  Cent Browser 5.3.1184.68, 64-bit, Chromium 150.0.7871.250, Windows), with a
  confirmed vanilla-Chromium side-by-side control. GitHub Security Advisory
  GHSA-p38g-9cq6-9xqg published.
- **2026-12-07** – Vendor (Cent Studio) releases the fix in Cent Browser
  5.3.1184.69.
- **2026-12-08** – **CVE-2026-147587** assigned and published by the VulnCheck CNA.

## Discoverer
**Enis Aksu** — [GitHub](https://github.com/EnisAksu) · [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## References
- [CVE-2026-147587](https://nvd.nist.gov/vuln/detail/CVE-2026-147587) (assigned by the VulnCheck CNA)
- GitHub Security Advisory: [GHSA-p38g-9cq6-9xqg](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-p38g-9cq6-9xqg)
- [Cent Browser](https://www.centbrowser.com/)
- [CVE-2025-12905 — Chromium Downloads Mark-of-the-Web bypass (fixed in 140.0.7339.80)](https://nvd.nist.gov/vuln/detail/CVE-2025-12905)
- [Mark-of-the-Web / SmartScreen — Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
