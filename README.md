# WORKORA-CYBER
WORKORA CYBER DATA
# Torodo Cyber Security Internship

<p align="center">
  <img src="https://img.shields.io/badge/Internship-Cyber%20Security-5B4B8A?style=for-the-badge" alt="Cyber Security Internship">
  <img src="https://img.shields.io/badge/Platform-Torodo%20by%20Workora-ED9B85?style=for-the-badge" alt="Torodo by Workora">
  <img src="https://img.shields.io/badge/Task%20Kits-02%E2%80%9306-6B9C9A?style=for-the-badge" alt="Tasks 2 to 6">
  <img src="https://img.shields.io/badge/Data-Synthetic-6C757D?style=for-the-badge" alt="Synthetic training data">
</p>

<p align="center">
  <strong>Hands-on defensive security exercises, documented task kits, analysis workflows, and project outcomes.</strong>
</p>

This repository organises my **Cyber Security internship task materials from Torodo by Workora**. The supplied task kits use a fictional transport company, **Ghatpath Coach Lines**, to create realistic defensive-security scenarios using synthetic data.

> **Repository status:** This initial version contains the five source task kits (Tasks 2–6) and the internship ID card. It is a structured starting point, not a claim that the exercises have been completed. Analysis scripts, findings, reports, test results, and final deliverables should be added as each task is completed and verified.

---

## Internship details

| Field | Details |
|---|---|
| Intern | **Jeet Soni** |
| Organisation / platform | **Torodo by Workora** |
| Internship field | **Cyber Security** |
| Internship ID | `TOR-2612-7Y3VM8` |
| Start date printed on ID | **26 December 2026** |
| ID valid until | **23 February 2027** |
| Task kits included | **Task 2 to Task 6** |
| Estimated task time | **About 122 hours in total**, based on the estimates in the five task briefs |

The dates above are transcribed from the supplied internship ID card. The ID validity date is not being represented as a confirmed internship end date.

## Project roadmap

The five included projects progress from foundational identity governance to applied threat hunting and capstone-level security engineering and risk management.

| Task | Project | Level | Estimated time | Main focus |
|---|---|---:|---:|---|
| 02 | [Quarterly User Access Review](tasks/02-quarterly-user-access-review/README.md) | Foundation | ~11 hours | Identity matching, leaver access, contractor access, role reviews, segregation of duties |
| 03 | [Threat Hunt in DNS Logs](tasks/03-threat-hunt-in-dns-logs/README.md) | Applied | ~18 hours | DNS log parsing, baselining, threat-hunt hypotheses, device attribution, detection logic |
| 04 | [SBOM Vulnerability Triage Tool](tasks/04-sbom-vulnerability-triage/README.md) | Capstone | ~33 hours | SBOM analysis, advisory matching, version comparison, CVSS, VEX, remediation prioritisation |
| 05 | [Multi-Factor Sign-In Policy and Rollout](tasks/05-mfa-policy-and-rollout/README.md) | Capstone | ~30 hours | Sign-in analysis, MFA policy simulation, second-factor selection, TOTP validation, rollout planning |
| 06 | [Supplier Risk Review and Tabletop Exercise](tasks/06-supplier-risk-review/README.md) | Capstone | ~30 hours | Third-party risk, evidence checking, risk modelling, control selection, contract review, incident tabletop |

### What each project is about

<details>
  <summary><strong>Task 02 — Quarterly User Access Review</strong></summary>

  Review employee and contractor identities against HR records and access policy. The exercise covers account-to-person matching across multiple systems, leaver and expired-contractor access, role appropriateness, segregation-of-duties conflicts, and evidence-based escalation.

  **Expected outputs described in the task brief:** `identity_map.csv`, `findings.csv`, `ESCALATION.md`, `ACCESS-REVIEW-REPORT.md`, and reproducible working files.
</details>

<details>
  <summary><strong>Task 03 — Threat Hunt in DNS Logs</strong></summary>

  Analyse synthetic DNS resolver logs from head office and depots. The exercise covers time-zone normalisation, parsing, duplicate and damaged-line handling, DHCP-based device attribution, baselining, testing hunt hypotheses, and documenting benign look-alikes.

  **Expected outputs described in the task brief:** `findings.csv`, `blocklist.txt`, `detections.md`, `HUNT-REPORT.md`, completed helper code, and passing tests.
</details>

<details>
  <summary><strong>Task 04 — SBOM Vulnerability Triage Tool</strong></summary>

  Build and test an offline Python workflow that reads CycloneDX SBOMs, advisory feeds, VEX statements, exploitation information, and historical tickets. The task focuses on accurate package/version matching, prioritisation, safe upgrade selection, and reproducible remediation outputs.

  **Expected outputs described in the task brief:** the `vulntriage` package, tests, CI workflow, generated `out/` files, `DESIGN.md`, `REMEDIATION-PLAN.md`, and `EXEC-SUMMARY.md`.
</details>

<details>
  <summary><strong>Task 05 — Multi-Factor Sign-In Policy and Rollout</strong></summary>

  Review historical sign-ins, model a multi-factor sign-in policy, assess unusual activity, and choose workable second-factor methods for different user groups. The exercise also covers TOTP validation, exception handling, account recovery, help-desk readiness, and a phased rollout with stop and rollback criteria.

  **Expected outputs described in the task brief:** policy code and tests, replay results, wrongly blocked sign-ins, policy-change analysis, second-step plan, rollout plan, help-desk script, staff guide, and decision paper.
</details>

<details>
  <summary><strong>Task 06 — Supplier Risk Review and Tabletop Exercise</strong></summary>

  Assess suppliers using their questionnaire answers and supporting evidence. The exercise covers supplier tiering, data-flow mapping, risk and loss estimation, cost-constrained security measures, contract improvements, incident response planning, and a supplier-breach tabletop exercise.

  **Expected outputs described in the task brief:** supplier classification, data map, checked answers, supplier reviews, risk simulation, measures comparison, contract changes, tabletop records, incident plan, and owner presentation.
</details>

---

## Repository structure

```text
torodo-cyber-security-internship/
├── README.md
├── .gitignore
├── NOTICE.md
├── assets/
│   └── torodo-intern-id-TOR-2612-7Y3VM8.webp
└── tasks/
    ├── 02-quarterly-user-access-review/
    │   ├── README.md
    │   ├── START-HERE.md
    │   ├── policy/
    │   ├── hr/
    │   ├── exports/
    │   ├── templates/
    │   └── tools/
    ├── 03-threat-hunt-in-dns-logs/
    │   ├── README.md
    │   ├── START-HERE.md
    │   ├── HUNT-BRIEF.md
    │   ├── LOG-FORMATS.md
    │   ├── logs/
    │   ├── network/
    │   ├── starter/
    │   ├── templates/
    │   └── tools/
    ├── 04-sbom-vulnerability-triage/
    │   ├── README.md
    │   ├── START-HERE.md
    │   ├── VULN-POLICY.md
    │   ├── VERSION-RULES.md
    │   ├── sboms/
    │   ├── advisories/
    │   ├── vex/
    │   ├── tickets/
    │   ├── registry/
    │   ├── starter/
    │   └── tools/
    ├── 05-mfa-policy-and-rollout/
    │   ├── README.md
    │   ├── START-HERE.md
    │   ├── sign_ins.csv
    │   ├── people.csv
    │   └── supporting policy and reference files
    └── 06-supplier-risk-review/
        ├── README.md
        ├── START-HERE.md
        ├── suppliers.csv
        ├── answers.csv
        ├── evidence.csv
        ├── risks.csv
        └── supporting policy and reference files
```

Each task folder preserves the supplied kit's internal filenames and directory layout so its instructions, starter code, datasets, templates, and validation tools remain together.

## Recommended workflow

1. Open the task folder and read `START-HERE.md` for the required minimum workflow.
2. Read that task's full `README.md` and policy/brief files before analysing the data.
3. Work inside the task's own folder. Keep generated outputs and your scripts with the task they belong to.
4. Follow the task's stated offline/lab-only rules. Do not test fictional systems or send the supplied datasets to external services.
5. Run the supplied checker or tests where provided. Record the actual command and its actual output; do not write that a check passed unless it did.
6. Add a short task-specific report explaining the method, evidence, results, limitations, and lessons learned.
7. Update this root README only after the corresponding work and outputs have been completed and verified.

## Tools and concepts covered

- **Python:** CSV/JSON/JSONL processing, parsing, automation, unit testing, and reproducible analysis.
- **Identity and access security:** access reviews, identity reconciliation, least privilege, leaver controls, and segregation of duties.
- **Threat hunting:** DNS telemetry, time normalisation, DHCP history, behavioural baselines, and detection engineering.
- **Software supply-chain security:** CycloneDX SBOMs, vulnerability advisories, package identifiers, version semantics, CVSS, VEX, and CI.
- **Authentication security:** MFA policy design, TOTP, sign-in risk analysis, account recovery, and controlled rollout.
- **Third-party risk:** supplier assurance, evidence validation, loss estimation, security controls, contractual safeguards, and incident exercises.

## Data handling and scope

- The task briefs state that the Ghatpath Coach Lines environment and its people, systems, domains, suppliers, and records are **fictional and synthetic**.
- These materials are for defensive learning and analysis. Follow the rules in each task kit; where a task requires offline analysis, keep it offline.
- Do not scan, resolve, contact, or attempt to access any system or entity named in the fictional scenarios.
- Do not upload the DNS logs, sign-in records, or other task datasets to public analysis services or unrelated online tools.
- Keep conclusions tied to evidence in the supplied files. Distinguish confirmed observations from assumptions and recommendations.

See [NOTICE.md](NOTICE.md) for the source-material and repository-scope note.

## Internship ID card

The following image is the Torodo internship ID supplied with these materials. It contains a scannable verification QR code.

![Torodo Cyber Security Intern ID](assets/torodo-intern-id-TOR-2612-7Y3VM8.webp)

> **Public-repository note:** This image and its QR code will be visible to anyone if this repository is public. Remove the image and this embed before publishing if you do not want the verification card exposed publicly.

## Author

**Jeet Soni** — Cyber Security Intern | Computer Science Engineering student

- GitHub: [JS-code7](https://github.com/JS-code7)
- LinkedIn: [Jeet Soni](https://www.linkedin.com/in/jeet-soni-01bb09337/)
- Portfolio: [Mission Control](https://mission-control-bytes.lovable.app/)

---

<p align="center">
  <sub>Torodo Cyber Security Internship · Task materials organised for learning, analysis, and documented project work.</sub>
</p>
