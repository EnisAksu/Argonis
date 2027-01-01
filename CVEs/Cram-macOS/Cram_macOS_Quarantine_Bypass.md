# Cram for macOS: Quarantine Attribute Not Propagated on Extraction

> Reported privately as GitHub Security Advisory · CVE: [CVE-2026-163773](https://www.cve.org/CVERecord?id=CVE-2026-163773) · [GitHub advisory](https://github.com/EnisAksu/Argonis/security/advisories/GHSA-h92p-r3q5-fg22) · **Fixed in [2.0.0](https://github.com/lukr54/cram/releases/tag/v2.0.0)** (2026-11-27) · Found and fixed by the vendor · Published: **2027-01-01**

## Overview
Cram for macOS before 2.0.0 does not pass the `com.apple.quarantine` attribute from a downloaded archive on to the files it extracts. macOS uses this attribute to decide whether Gatekeeper checks an app or script when it is first opened. Files extracted with an affected version are therefore not checked.

The vendor found and fixed this issue and described it in the 2.0.0 changelog. This write-up documents it and the affected versions.

## Affected Products
- **Vendor:** Nexal IT, open source
- **Product:** Cram for macOS (Apple silicon), including the standalone `cram-extract`
- **Affected versions:** `>= 1.0.0, < 2.0.0` (VulnCheck)
- **Fixed version:** **2.0.0**, fix commit [`d2bbb6e`](https://github.com/lukr54/cram/commit/d2bbb6e34466b154bd50279b2e2c19e26a947fd6)

## Impact
An attacker can deliver an app or script inside a downloaded archive. If the victim extracts it with an affected version and opens it, Gatekeeper does not check it. User interaction is required: the victim must extract and open the file.

## Evidence
- **Source review:** the source code of 1.0.0, 1.0.2, 1.1.0, 1.2.0, 1.3.0, 1.3.1 and 1.3.2 contains no code that reads or writes extended attributes. Version 2.0.0 adds `crates/cram-core/src/engine/quarantine.rs`, which copies the archive's attribute to every extracted file and directory.
- **Vendor statement:** according to the 2.0.0 changelog, `unzip`, `ditto` and `bsdtar` copy the archive's mark, while Cram "copied it onto nothing".
- **Vendor measurement:** a comment in `quarantine.rs` records that Cram 1.3.2 marked none of the extracted files on macOS 26.5.1.

The researcher verified this in the source code and did not run the affected versions on macOS.

## How to Check
Expected on an affected version, based on the evidence above:

```sh
xattr -w com.apple.quarantine "0083;00000000;Safari;" poc.zip
cram x poc.zip -o out
xattr -l out/*        # no com.apple.quarantine on affected versions
```

## Severity
- **CVSS v3.1:** 7.8 (High), `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`
- **CWE-693:** Protection Mechanism Failure

The final score is set by the CNA.

## Solution
Update to Cram 2.0.0 or later.

## Timeline
- **2026-11-26** – The vendor committed the fix.
- **2026-11-27** – The vendor released 2.0.0 and described the issue in the changelog.
- **2026-12-28** – Affected versions verified in the source code by Enis Aksu.
- **2026-12-28** – Affected versions reported to the vendor in the GitHub advisory.
- **2027-01-01** – Published in this repository.

## Credit
**Enis Aksu** ([@EnisAksu](https://github.com/EnisAksu)) and **Ulysses Horkan** ([@lukr54](https://github.com/lukr54))

- **Discovery and fix:** Ulysses Horkan (Nexal IT)
- **Affected-version analysis, reporting and CVE request:** Enis Aksu

## References
- [Cram 2.0.0 release notes](https://github.com/lukr54/cram/releases/tag/v2.0.0)
- [Fix commit](https://github.com/lukr54/cram/commit/d2bbb6e34466b154bd50279b2e2c19e26a947fd6)
- [CWE-693: Protection Mechanism Failure](https://cwe.mitre.org/data/definitions/693.html)
