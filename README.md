# EvilStorm 2.0 — Public Demo

**Release:** `v2.0.0-demo`  
**Release channel:** Public Demo / Preview  
**Platform focus:** Termux on Android (ARM64)

EvilStorm is a cybersecurity and digital-protection toolkit prototype.
This public demo contains a limited set of command-line utilities for
IP intelligence and TLS certificate inspection.

## Included components

| Component | Purpose | Current demo limitation |
|---|---|---|
| IPIntel v2 | Public IP metadata lookup and reverse-DNS query | Depends on the third-party `ipwho.is` service; availability and data accuracy are not guaranteed |
| SSLCheck | TLS certificate and hostname verification for a supplied domain | Termux CA bundle path is environment-specific; output must be reviewed |

## Not included

This is not a full transfer of the private development workspace. The
public demo intentionally excludes forensic case files, financial
evidence, personal data, private keys, internal trust stores, local
machine state, release-staging material, experimental deployment
harnesses, and unreviewed historical archives.

## Installation (Termux)

Install the dependencies:

```bash
pkg update
pkg install bash curl jq python openssl dnsutils figlet lolcat
```

Copy the scripts from `tools/` to a directory in your Termux home and
make them executable:

```bash
chmod +x tools/ipintel2 tools/sslcheck
```

Run:

```bash
bash tools/ipintel2
bash tools/sslcheck
```

The scripts perform lookups against public infrastructure. Only query
systems and domains you are authorized to assess. Do not use the output
as a substitute for a professional security assessment.

## Scope and maturity

This is a demonstration snapshot, not a production release. The
included scripts have not been independently security-certified or
subjected to an external penetration test. The broader EvilStorm
project contains additional components that are not part of this
public package and are not represented as accepted or production-ready
by this release.

## Release integrity

See `SHA256SUMS` for file-level SHA-256 checksums. The ZIP file checksum
should be published in the GitHub Release description after upload.

## License

No open-source license is granted by this demo package. All rights
remain with the copyright holder unless a separate license is added.
