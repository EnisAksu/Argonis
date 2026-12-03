# Free Download Manager for macOS — Quarantine (Gatekeeper) Bypass (CVE-2026-144215)

> **CVE-2026-144215** — Assigned and published. Title: *"Free Download Manager
> for macOS before 6.27.0.6265 Gatekeeper Bypass via Missing Quarantine
> Attribute."* Affected: **Free Download Manager < 6.27.0.6265**. On
> **2025-04-21** the vendor (FreeDownloadManager.org) confirmed in writing:
> *"MoTW installation for downloaded files will be added in the next version of
> FDM for Windows and macOS."* Because the fix was being **added** for macOS,
> the macOS application was affected at that time. The fix shipped in
> **6.27.0.6265**, whose changelog adds internet-source marking for Windows and
> macOS. This is the macOS counterpart of the Windows issue **CVE-2026-142777**.

## Vulnerability Overview
Free Download Manager (FDM) for **macOS** does not apply the
`com.apple.quarantine` extended attribute to files it downloads from the
internet. On macOS, this attribute is the equivalent of the Windows
Mark-of-the-Web (Zone.Identifier): it is what causes **Gatekeeper** to evaluate
a downloaded application or executable on first launch and to warn the user that
the file "was downloaded from the Internet" (and, for unsigned / un-notarized
apps, to block or gate execution). Because FDM does not set this attribute,
files it downloads are treated as **local and trusted**, and Gatekeeper's
first-launch checks are **silently bypassed**.

This is the macOS counterpart of the Windows issue tracked as **CVE-2026-142777**
("Free Download Manager for Windows through 6.26.2.6190 Mark-of-the-Web Bypass").

## Background — how macOS "Mark-of-the-Web" works
When a file is downloaded by a modern browser (Safari, Chrome, Edge, Firefox),
macOS tags it with the `com.apple.quarantine` extended attribute. On first
launch of a quarantined app or executable, **Gatekeeper**:

- verifies the developer signature and **notarization** status,
- shows the "*&lt;app&gt; is an app downloaded from the Internet. Are you sure you
  want to open it?*" prompt, and
- blocks apps from unidentified developers unless the user explicitly overrides.

A download tool is expected to propagate this quarantine attribute to the files
it writes, so that these protections still apply. FDM for macOS does not.

## Vulnerability Description
Files written to disk by FDM for macOS carry **no `com.apple.quarantine`
attribute**. As a result:

- The file is treated by macOS as a local, user-created file.
- Gatekeeper performs **no** first-launch signature/notarization check.
- **No** "downloaded from the Internet / unidentified developer" prompt is shown.
- Un-notarized or malicious applications, scripts, and executables can run
  without the warnings that would normally precede them.

## Impact
- **Security control bypass:** Gatekeeper / notarization enforcement is defeated
  for anything downloaded through FDM.
- **Code execution with no warning:** A malicious `.app`, `.pkg`, shell script,
  or Mach-O executable delivered via FDM can be launched by the victim without
  the standard Gatekeeper prompt.
- **User deception:** The victim has no on-screen signal that the content came
  from an untrusted internet source.

## Verification (how to reproduce / confirm)
On a file downloaded with FDM for macOS, inspect its extended attributes:

```bash
xattr -p com.apple.quarantine "/path/to/downloaded/file"
```

- **Vulnerable:** the command returns no value / "No such xattr" — the quarantine
  flag is absent, so Gatekeeper will not gate the file.
- **Expected (safe) behavior:** the attribute is present (a value like
  `0083;<hex-timestamp>;<app>;<UUID>`), and Gatekeeper evaluates the file on
  first launch.

Compare against the same file downloaded via a browser, which **will** carry the
attribute.

## Affected Products
- **Product:** Free Download Manager for **macOS**
- **Vendor:** FreeDownloadManager.org
- **Version(s) Affected:** Free Download Manager for macOS **through 6.26.2.6190**
  (6.26.2.6190, released 2025-04-04, was the current build at the time of the
  2025-04-20/21 disclosure). Earlier 6.x macOS builds are affected as well.
- **Patched Version(s):** **6.27.0.6265** (released 2025-05-06/07). Its changelog
  adds *"marking downloaded files as files downloaded from the Internet (Windows
  and macOS only)"* — i.e., propagation of the quarantine / Mark-of-the-Web flag.
- **CVE:** **CVE-2026-144215** — "Free Download Manager for macOS before
  6.27.0.6265 Gatekeeper Bypass via Missing Quarantine Attribute"
  (affected: Free Download Manager < 6.27.0.6265).

## CVSS (Proposed)
> Provisional — finalize once the affected version and exact attack preconditions
> are confirmed.

- **Base Score (proposed):** **8.1 (High)**
- **Vector String:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:N`
- **Attack Vector:** Network (file download)
- **Privileges Required:** None
- **User Interaction:** Required (victim launches the downloaded file)
- **Impact:** Code execution / security-control bypass

## CWE
- **CWE-693: Protection Mechanism Failure** (failure to propagate the macOS
  quarantine attribute, defeating Gatekeeper).

## Disclosure Timeline
- **2025-04-17** – Enis Aksu sent FDM the MotW bypass details (Windows client,
  versions 6.26.0.6142 and 6.26.2.6190); FDM acknowledged receipt the same day.
- **2025-04-20** – Windows Mark-of-the-Web bypass publicly disclosed in this
  repository by Enis Aksu.
- **2025-04-21** – Vendor reply: *"MoTW installation for downloaded files will be
  added in the next version of FDM for **Windows and macOS**."* — confirming the
  macOS app also lacked download-trust propagation at that time.
- **2025-05-06/07** – **FDM 6.27.0.6265** released; changelog adds marking
  downloaded files as internet-sourced for **Windows and macOS** — the fix for
  this quarantine/MotW propagation gap.
- **2026-12-03** – Windows issue assigned **CVE-2026-142777** by VulnCheck (CNA);
  macOS variant tracked separately for its own CVE request.
- **2026-12-03** – macOS issue assigned and published as **CVE-2026-144215**
  ("Free Download Manager for macOS before 6.27.0.6265 Gatekeeper Bypass via
  Missing Quarantine Attribute").

## Discoverer
**Enis Aksu** — [GitHub](https://github.com/EnisAksu) · [LinkedIn](https://www.linkedin.com/in/EnisAksu)

## References
- [CVE-2026-142777 — Free Download Manager (Windows) MotW bypass](./CVE-2026-142777%20-%20Free%20Download%20Manager.md)
- [Apple — Safely open apps on your Mac (Gatekeeper)](https://support.apple.com/en-us/102445)
- [Apple — Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)
- [ATT&CK T1553.001 — Subvert Trust Controls: Gatekeeper Bypass](https://attack.mitre.org/techniques/T1553/001/)
- [FDM 6.27.0.6265 changelog (adds internet-source marking for Windows and macOS) — Neowin](https://www.neowin.net/software/free-download-manager-62626190/)
