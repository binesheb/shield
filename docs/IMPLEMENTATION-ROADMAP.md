# shield — Implementation Roadmap

**Canonical engineering roadmap** · Review baseline: 2026-12-14 · Status: **IN PROGRESS — installer validation finding identified**

- Repository: `binesheb/shield`
- Product scope, lifecycle, users, supported platforms, data classes and constraints: derive from PRD, README, source and deployment evidence. Unknowns remain NOT ASSESSED.

## Standards baseline (apply proportionately)

- [NIST SSDF SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final) for secure SDLC.
- [OWASP ASVS 5.0.0](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [Cheat Sheets](https://cheatsheetseries.owasp.org/) for web/API only; select verification level after threat modelling.
- [CWE](https://cwe.mitre.org/) for weakness classification.
- [SLSA v1.2](https://slsa.dev/spec/v1.2/) and [OpenSSF Scorecard](https://scorecard.dev/) for supply-chain security.
- Applicable [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) and vendor hardening guidance for actual platforms.
- Adapt for desktop/mobile/embedded/network/data/library/docs projects; this roadmap is not a certification claim.

## Requirements and architecture

- [ ] Identify authoritative PRD; record PRD NOT PRESENT if absent and decide whether one is needed.
- [ ] Trace requirements to source components, tests and acceptance evidence; reconcile stale/contradictory documents.
- [ ] Document scope, users, data classification, interfaces, dependencies, trust boundaries and threat model.
- [ ] Maintain architecture diagrams and ADRs for material decisions.
- [ ] Link existing plans/security/operations documents; keep this as the canonical implementation roadmap.

## Phases

| Phase | Exit criteria | Status |
|---|---|---|
| P0 Discovery | Inventory PRD, source, tests, dependencies, CI, deployment, documentation | NOT ASSESSED |
| P1 Design | Architecture, threat model, data flows, ADRs and acceptance criteria | NOT ASSESSED |
| P2 Foundation | Reproducible build, config/secrets model, CI and test harness | NOT ASSESSED |
| P3 Delivery | Traceable feature implementation and acceptance tests | NOT ASSESSED |
| P4 Assurance | Security, dependency, static, integration, resilience and recovery tests | NOT ASSESSED |
| P5 Release | Versioning, release notes, SBOM, provenance/signing where feasible, deployment and rollback | NOT ASSESSED |
| P6 Operations | Monitoring, alerting, backup/restore, support and vulnerability response | NOT ASSESSED |

## Security and privacy workstream

- [ ] Threat model assets, entry points, trust boundaries and abuse cases.
- [ ] Verify authentication, authorization, least privilege and tenant/site isolation where applicable.
- [ ] Validate input/output, file handling, injection defenses, rate limits and abuse protections.
- [ ] Scan secrets; protect credentials in source, logs, images, CI and artifacts; define rotation and incident response.
- [ ] Review cryptography, key/certificate lifecycle, data minimization, retention, deletion and auditability.
- [ ] Review dependencies, provenance, licenses, patching, CI permissions, branch protection and workflow pinning.
- [ ] Review container/host/network exposure, service accounts, filesystem permissions and backups where applicable.
- [ ] For device/firmware, assess enrollment, debug interfaces, secure boot, signed OTA and anti-rollback.
- [ ] Record findings with stable ID, severity, confidence, path/line, evidence, impact, standard mapping, remediation, verification and residual risk.

## Quality, release and operations gates

- [ ] Automated unit/integration/end-to-end and negative/authorization tests as relevant.
- [ ] Static analysis, lint/format/type checks, dependency/SCA, license and secret scans.
- [ ] IaC/container/device/configuration scans as applicable.
- [ ] SBOM and artifact integrity/provenance; signing where supported.
- [ ] Performance, compatibility, accessibility and resilience checks as relevant.
- [ ] Migration, backup restore, rollback and disaster-recovery rehearsal for stateful systems.
- [ ] Document installation, configuration, ports/network flows, secrets, data persistence, migrations, health checks, monitoring, backup/restore, upgrades, rollback and support.

## Work register and status rules

Allowed statuses: **NOT ASSESSED, OPEN, PLANNED, IN PROGRESS, BLOCKED, FIXED—UNVERIFIED, VERIFIED, ACCEPTED RISK**. VERIFIED requires implementation evidence, test result, reviewer and date. Accepted risk requires rationale, approver and review date. Never infer compliance from a checklist.

| ID | Task | Priority | Status | Acceptance evidence |
|---|---|---|---|---|
| ENG-001 | Complete repo, PRD and requirements baseline | High | NOT ASSESSED | Inventory and traceability |
| SEC-001 | Threat model and applicable security assessment | High | NOT ASSESSED | Threat model and mapped tests |
| QA-001 | Automated quality/security gates | High | NOT ASSESSED | Passing CI reports |
| OPS-001 | Deployment, rollback and recovery validation | High | NOT ASSESSED | Rehearsal or justified N/A |

Every finding must record severity, confidence, exact path/line, evidence, impact, applicable control, remediation, verification criteria, dependency, owner only if known and residual risk.

## Change control

Documentation changes may proceed safely. Production, credentials, personal data, network exposure, firmware, destructive migrations and persistent storage changes require explicit approval, backup, change plan and rollback. Do not claim fixes without implementation and verification. Reassess each audit cycle and preserve history.

## Review log

| Date | Result |
|---|---|
| 2026-12-14 | Standard roadmap baseline created; project-specific state remains NOT ASSESSED pending evidence-based review |


## Evidence-based security finding — 2026-12-14

| ID | Severity | Finding | Evidence | Status | Tracking |
|---|---|---|---|---|---|
| SHIELD-SEC-001 | P1 | Installer provenance changes during UAC elevation | `installer/install.ps1` re-downloads the installer from mutable `main` in `Ensure-Admin`, even when `SHIELD_VERSION` selects a different release/tag. | OPEN — no fix claimed | https://github.com/binesheb/shield/issues/9 |

## Installer defect corrected on review branch

- Fixed a malformed duplicate PowerShell `param` declaration in `Test-File` that prevented reliable script parsing.
- Added a Windows PowerShell parser/parameter-binding CI check.
- Status: VERIFIED for parser and Test-File behavior by GitHub Actions runs 2 and 5 (https://github.com/binesheb/shield/actions/runs/49336373330; https://github.com/binesheb/shield/actions/runs/49337435702). A full Windows release/service installation is still not verified.
