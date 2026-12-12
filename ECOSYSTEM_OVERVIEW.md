# EvilStorm 2.0 — Ecosystem Overview

## Mission

EvilStorm aims to bring together practical cybersecurity utilities and digital-protection workflows in a modular ecosystem for individual users, developers and organizations.

## Architectural model

The intended system is organized around a CORE layer and six connected capability areas:

1. **CORE** — command interface, configuration, execution, validation and reporting.
2. **SECURITY** — local diagnostics, configuration checks and integrity controls.
3. **INTELLIGENCE** — IP, WHOIS, DNS, HTTP and TLS information gathering.
4. **FORENSICS** — provenance-aware evidence records, hashes, timestamps and structured reports.
5. **AUTOMATION** — repeatable workflows and future orchestration/integrations.
6. **ENTERPRISE** — future administration, policy and organizational reporting.
7. **EDUCATION / DEVELOPER** — documentation, extension points and learning resources.

These are architectural workstreams. They must not be read as a claim that all seven areas are complete or integrated into one running product.

## Environment foundation

A historical lab inventory recorded Android 15 / ARM64, Termux, Kali NetHunter ARM64, KeX/TigerVNC with XFCE, and tools including Nmap, Python, Git, OpenSSL and curl. The recorded Kali lab path was `/root/EvilStorm-Lab`.

This is a historical environment snapshot. Current availability, versions and platform compatibility require fresh verification.

## Public Demo components

The limited public demo exposes:
- `tools/ipintel2`
- `tools/sslcheck`

The demo is a curated subset, not a complete distribution of internal project code or forensic workflows.

## Integrity principles

- Use SHA-256 to verify release files.
- Keep release manifests synchronized with exact published content.
- Distinguish current verification from historical test records.
- Do not expose private keys, credentials, confidential evidence or internal case records.
- Do not claim certification or production readiness without independent evidence.
