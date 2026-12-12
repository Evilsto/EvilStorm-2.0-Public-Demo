# Release Scope and Curation Record

This package was curated from the uploaded project-transfer archive.

Included:
- IPIntel v2 command-line utility.
- SSLCheck command-line utility.
- Public-facing documentation and demo limitations.

Not included:
- IPIntel v1 because its input validation is weaker than v2.
- WHOIS utility because its referenced parser dependency was not present
  alongside the archived standalone script.
- Kali launcher and root filesystem because the launcher alone is not a
  self-contained EvilStorm demo and depends on a separate local Kali rootfs.
- Keystore, GPT connector, private trust-anchor material, internal test
  fixtures, forensic registers, wallet addresses, and audit dossiers.

This curation is not a full source-code security audit. It is a conservative
publication boundary based on the archive contents reviewed for this release.
