# EvilStorm 2.0 — Ecosystem Roadmap

**Document status:** Public roadmap  
**Baseline date:** 12 December 2026  
**Release context:** `v2.0.0-demo`  
**Status policy:** Historical verification, current public-demo scope, and future plans are reported separately.

## 1. Product direction

EvilStorm is being developed as a modular cybersecurity and digital-protection ecosystem. The intended architecture connects command-line tools, local security workflows, intelligence gathering, evidence handling, automation, and future enterprise/developer capabilities.

This roadmap describes the intended direction. It does **not** claim that every planned module is implemented, integrated, independently audited, or production-ready.

## 2. Public Demo scope

The current public demo is deliberately limited to two command-line tools:

- **IP Intelligence (`tools/ipintel2`)** — public-IP intelligence lookup and reporting through an external data provider, with JSON and text output.
- **SSL Analyzer (`tools/sslcheck`)** — TLS certificate inspection and hostname/certificate verification for DNS hostnames.

The repository also includes release documentation and a SHA-256 manifest. The public demo does not represent the complete internal EvilStorm development environment.

## 3. Ecosystem architecture

The target architecture is organized into seven workstreams:

| Workstream | Intended responsibility | Status |
|---|---|---|
| CORE | CLI entry point, configuration, execution, validation, orchestration, reporting | Architecture defined; integration remains subject to component-level verification |
| SECURITY | Local security diagnostics, configuration and integrity checks | Historical components/tests recorded; current integration requires revalidation |
| INTELLIGENCE | IP, WHOIS, DNS, HTTP and TLS intelligence modules | Selected tools exist; only IP Intelligence and SSL Analyzer are in this public demo |
| FORENSICS | Evidence provenance, hashes, timestamps, structured records and reproducible reports | Internal workstreams and registers recorded; not included in the public demo |
| AUTOMATION | Repeatable workflows, scripting and future AI-assisted orchestration | Planned/in progress; no claim of complete autonomous operation |
| ENTERPRISE | Policy, deployment, administration, reporting and organizational workflows | Planned |
| EDUCATION / DEVELOPER | Documentation, developer interfaces, learning and extension mechanisms | Planned |

A broader target architecture has previously been described as approximately 40 modules. This is a planning target, not a count of completed or publicly released modules.

## 4. Platform foundation

The historical lab inventory recorded the following environment:

- Android 15 on ARM64.
- Termux as the mobile command-line environment.
- Kali NetHunter ARM64.
- KeX / TigerVNC with XFCE for a local graphical session.
- A Kali lab path recorded as `/root/EvilStorm-Lab`.
- Tooling recorded at the time included Nmap, Python, Git, OpenSSL and curl.

These are historical inventory records, not a live attestation of the current device state. Platform compatibility and individual capabilities must be retested for each release.

Target platform directions include Android/Termux, Kali/Linux, Windows, WSL and selected cloud environments. Their inclusion in the roadmap does not imply that every target currently has a supported installer or validated build.

## 5. Delivery roadmap

### Track A — Public Demo stabilization
- Keep the public scope narrow and reproducible.
- Maintain source-to-release SHA-256 manifests.
- Test supported Termux behavior and document dependencies.
- Track defects and limitations openly.
- Avoid publishing internal forensic records, private keys, credentials, personal data or lab-only material.

### Track B — CORE integration
- Define stable command interfaces and configuration rules.
- Establish common exit-code and error-handling conventions.
- Standardize JSON/text report schemas.
- Add component registration and version reporting.
- Validate orchestration only after individual modules pass tests.

### Track C — Security and intelligence modules
- Improve input validation, provider failure handling and timeouts.
- Add DNS, WHOIS and HTTP modules only after dependency and output validation.
- Ensure TLS checks fail closed when certificate verification fails.
- Document external services, data disclosures and rate limits.

### Track D — Integrity and forensic workflow
- Standardize SHA-256 manifests and signed release artifacts.
- Record timestamps, source provenance and tool versions.
- Separate verified facts from candidates, partial records and unresolved conflicts.
- Keep private case data and evidence registers outside public repositories.

### Track E — Automation and integrations
- Add repeatable workflows with explicit permissions and logs.
- Introduce integrations through documented interfaces.
- Treat AI-assisted functions as decision support; retain human review for security-sensitive actions.

### Track F — Cross-platform and enterprise readiness
- Build and test platform-specific packaging.
- Define configuration, policy and update mechanisms.
- Add centralized reporting and administrative controls only after security review.
- Perform threat modeling, independent review and deployment testing before production claims.

### Track G — Education and developer ecosystem
- Publish user and developer documentation.
- Define extension interfaces and contribution rules.
- Provide safe lab exercises and reproducible examples.
- Maintain a compatibility matrix for supported versions.

## 6. Release gates

A component may be marked **VERIFIED** only when its source revision, dependencies, tests, expected outputs and integrity record are available and reproducible.

A public release should not be promoted beyond demo/pre-release status until:
1. All included files match the release manifest.
2. Runtime tests pass on each declared supported platform.
3. Security-relevant failures are handled explicitly.
4. Documentation and limitations match actual behavior.
5. A release review confirms that no private keys, credentials, personal data or internal case material are included.

Independent security certification, penetration testing and production readiness must not be claimed unless separately evidenced.

## 7. Status vocabulary

- **VERIFIED** — supported by reproducible evidence for the stated revision and environment.
- **HISTORICALLY VERIFIED** — recorded as tested previously; not a current live-state guarantee.
- **PUBLIC DEMO** — included in the limited public repository/release.
- **IN PROGRESS** — work exists but acceptance criteria are not all met.
- **PLANNED** — intended future capability; not represented as implemented.
- **NOT INCLUDED** — deliberately excluded from the public demo.

## 8. Security and publication boundary

The public repository is a curated demonstration. Internal forensic material, recovery registers, wallet/address records, private keys, signing material, unpublished lab artifacts and confidential operational data must remain outside the public repository unless separately reviewed and explicitly approved for publication.

## 9. Current release statement

`v2.0.0-demo` is a limited public demonstration containing IP Intelligence and SSL Analyzer. It is not the full ecosystem, not an independent security certification, and not a production-readiness declaration.

The roadmap will be updated as components meet documented acceptance criteria.
