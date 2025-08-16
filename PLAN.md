# PLAN: Cortex XSOAR Pack – Vulners + OTX for IoT Threats, CVEs & Remediation

This plan turns the PRD into an actionable task tree to deliver a production-ready Cortex XSOAR content pack.

---

## 0) Milestones & Sequencing
- M0: Project setup & pack skeleton ready
- M1: Vulners integration implemented + unit tests
- M2: OTX integration implemented + unit tests
- M3: Automation scripts implemented + unit tests
- M4: Playbooks authored + test playbooks validated
- M5: Docs complete (README, Use-case guide) + packaging
- M6: Release candidate validated (lint/format/validate, smoke test)

---

## 1) Project Setup
- Tasks
  - Choose pack name: `Packs/IoT-Threats-Vulners-OTX`
  - Initialize repo scaffolding
  - Enable pre-commit hooks, linting, typing
  - Install dev toolchain
- Subtasks
  - Repo structure
    - Packs/IoT-Threats-Vulners-OTX/
      - Integrations/
      - Scripts/
      - Playbooks/
      - TestPlaybooks/
      - IncidentFields/ (optional)
      - Layouts/ (optional)
      - Classifiers/ (optional)
      - ReleaseNotes/
      - README.md
      - pack_metadata.json
  - Tooling
    - Python 3.8
    - demisto-sdk, pytest, requests, mypy, flake8/ruff, black
    - Configure `.vscode/`, `.gitignore`, `requirements-dev.txt`
- Acceptance
  - `demisto-sdk validate` passes on empty pack skeleton

---

## 2) API Contracts & Credentials
- Tasks
  - Document Vulners endpoints & fields (CVE fetch, search)
  - Document OTX endpoints & fields (IP, URL/domain, indicator search)
  - Define common output schemas for enrichments
- Subtasks
  - Define client contracts (auth, base URL, timeouts, retries, rate limits)
  - Map fields → XSOAR Context (CVE ID, CVSS, exploitability, references, pulse/campaign info)
  - Secret storage plan via XSOAR Credentials (integration parameters)
- Acceptance
  - Contracts reviewed; example payloads captured; edge cases noted

---

## 3) Pack Scaffolding
- Tasks
  - Create `pack_metadata.json` (name, description, tags, support, categories)
  - Create base README with overview & setup
- Subtasks
  - Add contribution guidelines snippet in README
  - Add initial ReleaseNotes entry (0.1.0)
- Acceptance
  - `demisto-sdk format` and `validate` pass

---

## 4) Integration: Vulners
- Commands
  - `vulners-cve` → Fetch CVE details by CVE ID
  - `vulners-search` → Search vulnerabilities by software/firmware string
- Tasks
  - Build Vulners client (auth header, base URL, retries, pagination)
  - Implement commands with argument validation & error handling
  - Normalize outputs (CVE, CVSS v2/v3, exploitability, references)
  - YAML & Docker image selection (demisto/python3:latest or pinned)
  - Unit tests with API response fixtures
- Subtasks
  - Error modes: 4xx/5xx, not found, rate limit; backoff
  - Performance: lightweight caching (memory) for repeated CVE lookups
  - Context paths: `Vulners.CVE`, `Vulners.Search`
- Acceptance
  - Lint & unit tests pass; demo commands work in XSOAR War Room

---

## 5) Integration: OTX (AlienVault)
- Commands
  - `otx-ip` → Enrich IP with reputation & related threats
  - `otx-url` → Enrich URL/domain with threat intel
  - `otx-indicator-search` → Search IoC generically
- Tasks
  - Build OTX client (API key header, base URL, timeout, retries)
  - Implement commands with IOC normalization (IP, domain, URL)
  - Normalize outputs ( pulses, malware, indicators, reputation )
  - YAML & Docker image selection
  - Unit tests with fixtures
- Subtasks
  - Edge cases: private IPs, malformed URLs, unobserved indicators
  - Rate limiting/backoff; pagination for pulses
  - Context paths: `OTX.IP`, `OTX.URL`, `OTX.Indicator`
- Acceptance
  - Lint & unit tests pass; demo commands work in XSOAR War Room

---

## 6) Automation Scripts
- Script A: Enrich IoT CVEs
  - Input: software/firmware string
  - Logic: call `vulners-search`; rank by CVSS; include exploitability; dedupe
  - Output: table + context `IoT.CVEs[]`
- Script B: Flag High-Risk IoCs
  - Input: IP/domain/URL
  - Logic: call OTX; if malicious OR any mapped CVE severity ≥ 8 → set incident severity=High; add tags
  - Output: context `IoT.Risk`, incident tags/fields
- Acceptance
  - Unit tests for logic branches (benign, malicious, missing data)

---

## 7) Playbooks
- Playbook 1: IoT Exposure Detection
  - Trigger: New IoT incident (or manual)
  - Steps
    - Gather inputs (IP, software)
    - `vulners-search` for CVEs
    - `otx-ip` / `otx-url` for IoCs
    - Decision: escalate severity if High-Risk
    - Outputs: context, notes, tags
  - Acceptance: TestPlaybook validates all branches
- Playbook 2: IoT Remediation Workflow
  - Trigger: High-severity IoT incident
  - Steps
    - Create Jira/ServiceNow ticket (fields: asset, CVEs, IoCs, severity, owners)
    - Notify SOC via Slack/Teams (summary + link)
    - Optional: PAN-OS block for confirmed IoCs
  - Acceptance: Dry-run with mocked integrations; audit notes created

---

## 8) Optional Content Entities
- Incident Type: `IoT Security Incident`
- Fields: `iot.software`, `iot.firmware`, `iot.cve.count`, `iot.risk.level`
- Layout: summary panels for CVEs & IoCs
- Classifier/Mapper: map inbound events to Incident Type
- Acceptance: Layout renders; fields populate in playbooks

---

## 9) Security, Performance, Scalability
- Secrets only via XSOAR Credentials; never log API keys
- Respect per-API rate limits; implement backoff
- Timeouts & retries configured; graceful errors to War Room
- Caching hot CVE lookups; avoid heavy payloads in context
- Document data retention and PII considerations

---

## 10) Testing & Quality Gates
- Unit tests: clients, command handlers, script logic (pytest)
- TestPlaybooks: happy path + edge cases
- Static checks: ruff/flake8, black, mypy (optional)
- XSOAR checks: `demisto-sdk lint`, `format`, `validate`
- Acceptance: All gates PASS before merging

---

## 11) CI/CD
- GitHub Actions (or similar)
  - Jobs: setup-python → install deps → demisto-sdk validate/lint → pytest
  - Artifact: validation report; coverage
- Branch policy: PR + codeowners review; no direct to main

---

## 12) Documentation & Enablement
- README (pack-level): overview, setup, commands, playbooks, examples
- Use Case Guide: end-to-end IoT detection/remediation walkthrough
- Release Notes: per version changes
- Screenshots: playbook flows, sample outputs

---

## 13) Release & Handover
- Versioning: start 0.1.0; bump semver per changes
- Packaging: marketplace-compatible; `demisto-sdk` packaging
- Tenant install: import pack, configure integrations, smoke test
- Handover: runbook + knowledge transfer session

---

## 14) Risks & Mitigations
- API rate limit/instability → retries, backoff, caching; feature flags
- Incomplete IoT fingerprints → allow manual inputs; plan CPE lookup as future
- Downstream integrations (Jira/Slack/PAN-OS) availability → graceful optional steps

---

## 15) Quickstart (optional commands)
```bash
# Create and activate venv
python3 -m venv .venv
source .venv/bin/activate

# Dev dependencies
pip install demisto-sdk[dev] pytest requests black ruff

# Initialize pack (run inside repo root)
demisto-sdk init --name "IoT-Threats-Vulners-OTX" --output Packs

# Validate skeleton
demisto-sdk format -a && demisto-sdk validate
```

---

## Definition of Done (DoD)
- All milestones M0–M6 completed
- CI green (lint, format, validate, tests)
- Playbooks pass TestPlaybooks
- Docs complete; secrets stored securely; release candidate installed and smoke-tested
