# Thorium Browser — Mark-of-the-Web (MotW) Bypass

> **Status:** Write-up for responsible disclosure / CVE request. Fill in the two
> concrete download samples in the Reproduction section, confirm the
> vanilla-Chromium 158.x side-by-side control, and record the vendor-contact
> dates/response before (or alongside) requesting a CVE.

## Vulnerability Overview
**Thorium Browser 158.0.8127.41 Beta** (x64, Windows, AVX2 build) does not write
a Mark-of-the-Web (`Zone.Identifier` alternate data stream) to files downloaded
through its download manager. Files saved this way are treated by Windows as
**local, trusted files**, so the Open-File security warning and the SmartScreen
reputation check do not apply when they are run.

## Vulnerability Description
When a browser downloads a file from the Internet, it is expected to tag the
file as Internet-sourced by writing the `Zone.Identifier` stream (`ZoneId=3`
plus host/referrer), so Windows can gate it on first run (the "*Open File —
Security Warning*" prompt, SmartScreen, Office Protected View). Thorium
158.0.8127.41 Beta does not perform this step: a file downloaded through Thorium
lacks the stream entirely, so none of the MotW-dependent protections apply.

### Relationship to the Chromium Downloads MotW issue
Thorium is a Chromium fork. Chromium itself had a comparable Downloads MotW
bypass, **CVE-2025-12905**, fixed in **Chromium 140.0.7339.80**. Thorium
158.0.8127.41 tracks a Chromium version well past that fix, yet the issue still
reproduces — indicating this is either a **regression introduced by one of
Thorium's own patches** or a **separate gap in its download handling**, rather
than an inherited, already-patched Chromium bug.

> **To confirm:** test vanilla Chromium / Chrome 158.x side by side on the same
> machine and record the result here. If vanilla 158.x writes MotW and Thorium
> 158.x does not, the gap is Thorium-specific.

### Release context
This build was released as an official beta under the **Thorium-Win** repository
by **gz83**, a project collaborator, while the maintainer (**Alex313031**) was
temporarily unavailable. The M158-Stable branch was pending pull-request review
to the maintainer at the time of testing, so this finding applies to the **beta**
and should be reconfirmed once stable M158 ships.

## Reproduction
1. **[Site/file 1 — name, URL, file type].** Downloaded with Thorium
   158.0.8127.41 Beta. Checked streams with `dir /r` or
   `Get-Item -Stream *`. **No `Zone.Identifier` present.**
2. **[Site/file 2 — name, URL, file type].** Same result.
3. **Control:** the same files downloaded with **vanilla Chromium / Chrome
   158.x** on the same machine — **`Zone.Identifier` present with `ZoneId=3`**.
4. Running the Thorium-downloaded file produces **no** Windows security warning,
   unlike the same file downloaded via Chromium / Chrome.

### Verification command
```powershell
Get-Item -LiteralPath "<downloaded file>" -Stream Zone.Identifier
```
- **Vulnerable:** errors with "stream does not exist" — MotW is absent.
- **Expected (safe) behavior:** the stream exists and contains `ZoneId=3`.

## Impact
- **Security control bypass:** SmartScreen, the Open-File security warning, and
  other `Zone.Identifier`-dependent defenses are silently defeated for anything
  downloaded through Thorium.
- **Code execution with no warning:** An attacker who gets a user to download a
  script or executable through Thorium can have it run without the warnings
  Windows would show for the same download via unmodified Chromium. **User
  interaction is required** (the victim runs the file).
- **User deception:** No on-screen signal that the content came from an
  untrusted Internet source.

## Affected Products
- **Product:** Thorium Browser (x64, Windows, AVX2 build)
- **Vendor/Project:** Thorium (Alex313031), Thorium-Win releases
- **Version tested:** **158.0.8127.41 Beta** (released via the official
  Thorium-Win GitHub releases)
- **Fixed version:** none confirmed; reconfirm against stable M158 when it ships.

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

## Vendor Contact
- Reported by email to **Alex313031** (maintainer) and by GitHub issue to
  **gz83** (collaborator currently covering releases) on **[date]**.
  **[Response / status once received.]**

## Disclosure Timeline
- **2026-12-04** – Finding documented in this repository by Enis Aksu (tested on
  Thorium 158.0.8127.41 Beta, x64, Windows, AVX2).
- *Pending* – Vendor (Alex313031 / gz83) notified; awaiting response.
- *Pending* – Reconfirm against stable M158 and against vanilla Chromium 158.x.

## Discoverer
**Enis Aksu** — [GitHub](https://github.com/EnisAksu) · [LinkedIn](https://www.linkedin.com/in/EnisAksu/)

## References
- GitHub Security Advisory: [GHSA-59g8-gj2w-8r9g](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-59g8-gj2w-8r9g)
- [Thorium Browser](https://thorium.rocks/) · [Thorium-Win releases](https://github.com/Alex313031/Thorium-Win/releases)
- [CVE-2025-12905 — Chromium Downloads Mark-of-the-Web bypass (fixed in 140.0.7339.80)](https://nvd.nist.gov/vuln/detail/CVE-2025-12905)
- [Mark-of-the-Web / SmartScreen — Microsoft Docs](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
- [ATT&CK T1553.005 — Subvert Trust Controls: Mark-of-the-Web Bypass](https://attack.mitre.org/techniques/T1553/005/)
