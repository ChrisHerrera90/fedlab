# FedLab: NIST 800-53 Authorization Package (Lab)

> **Lab / portfolio project.** Nimbridge, Inc. and the Rural Infrastructure Grants Office (RIGO) are **fictional**. All data is **synthetic**. This is not a real ATO, not FedRAMP experience, and not a production system.

## What this is
FedLab is a small system I'm building in AWS and taking through the full federal security authorization lifecycle, the same work GRC analysts and ISSOs do on FedRAMP and FISMA programs. One system carries through three projects, and each builds on the last.

First, I **document** it. Following the NIST Risk Management Framework (RMF), I describe the system, categorize its data under FIPS 199, select and tailor NIST SP 800-53 Rev 5 Moderate controls, build the system with Terraform, and write the **System Security Plan (SSP)**. Every claim in it is backed by real configuration evidence.

Next, I **assess** it. Working as an independent assessor would, I test those controls, rate each finding by risk, track the fixes in a **Plan of Action and Milestones (POA&M)**, prepare a simulated authorization decision, and run one month of **continuous monitoring**.

Finally, I **automate** it. I turn the manual compliance work into code, using policy-as-code checks, an automated evidence pipeline and **OSCAL**, to produce a machine-readable authorization package in the style of **FedRAMP 20x**.

The result: one system taken from an empty AWS account to documented, assessed and continuously monitored, with evidence for every step.

## Scenario (fictional)
**Nimbridge, Inc.** is a small SaaS cloud service provider. Its product, **Nimbridge Intake**, is a web portal where the public submits requests and agency staff sort and handle them. **RIGO**, its first federal customer, uses it for questions from grant applicants and needs an agency authorization (FISMA / OMB A-130) at the **NIST SP 800-53 Rev 5 Moderate** baseline.

## Why I'm building this
I'm moving into GRC from healthcare and small-business operations. As a Doctor of Naprapathic Medicine, I spent seven years in clinical practice in rural New Mexico, where protecting patient records under HIPAA was part of every visit. As the digital marketing and IT operations manager for an online coaching business, I ran the company's cloud platforms: I audited staff permissions in our CRM, wrote our phishing policy, and built automations, increasingly AI-assisted, to take repetitive work off the team.

GRC is where those two worlds meet: technology and security on one side, business goals on the other. I'm aiming for a GRC analyst or engineer role on FedRAMP and FISMA programs. Helping small and mid-sized companies earn FedRAMP certification lets them bring new services to the federal government, and I want to be part of that.

This project shows how I work. I write audit-ready documentation, I back every claim with real evidence, and I build automation so compliance work can scale instead of piling up. The goal throughout is the business's goal: security that enables growth, not security for its own sake.

## The 3-project plan
All three projects use the same system, so each one builds on the last.

| Project | Focus | Skills demonstrated | Status |
|---|---|---|---|
| **1. Document** | I build a small system in AWS and write the security documentation an agency needs before it can authorize that system. The work follows the RMF steps Prepare, Categorize, Select and Implement, and ends in a System Security Plan backed by real configuration evidence. | • NIST RMF (SP 800-37 Rev 2)<br>• FIPS 199 security categorization (SP 800-60)<br>• NIST SP 800-53 Rev 5 control selection and tailoring (Moderate baseline)<br>• Organization-defined parameters (FedRAMP Moderate values)<br>• Shared responsibility and control inheritance<br>• Authorization boundary and data-flow diagrams<br>• System Security Plan writing (SP 800-18)<br>• Control-to-evidence mapping<br>• Incident response planning (SP 800-61 Rev 3)<br>• Contingency planning (SP 800-34)<br>• AWS security: IAM Identity Center + MFA, Organizations, CloudTrail, Config, Security Hub, GuardDuty, KMS<br>• Terraform (infrastructure as code)<br>• Python + boto3 asset inventory<br>• Git / GitHub | In progress |
| **2. Assess** | I assess the Project 1 controls the way an independent assessor would and record every finding with a risk rating. I then track the fixes in a plan of action, prepare a simulated authorization decision, and run one month of continuous monitoring. | • Control assessment (SP 800-53A)<br>• Security Assessment Plan and Report (SAP / SAR)<br>• Findings and risk ratings<br>• POA&M management<br>• Authorization decision and risk acceptance (simulated)<br>• Continuous monitoring (ConMon) reporting<br>• Vulnerability management and remediation tracking<br>• Change control and security impact analysis | Planned |
| **3. Automate** | I turn the manual compliance work from Projects 1 and 2 into code, so evidence is collected and checked automatically. The result is a machine-readable authorization package in the style of FedRAMP 20x. | • Policy as code (OPA / Rego)<br>• Automated evidence collection<br>• CI/CD compliance checks (GitHub Actions)<br>• OSCAL (machine-readable SSP and controls)<br>• FedRAMP 20x / 2026 Consolidated Rules concepts<br>• Python automation and AWS APIs | Planned |

## Project 1 progress
| Phase | Output | Status |
|---|---|---|
| 0. Setup & guardrails | Separate AWS account, no root credentials, SSO with MFA, budget alerts, this repo | ✅ Nov 2026 |
| 1. Prepare | System description, roles, authorization boundary and data-flow diagrams | ⏳ |
| 2. Categorize | FIPS 199 categorization memo | ⏳ |
| 3. Select | Control selection workbook (21 controls) | ⏳ |
| 4. Implement | FedLab built with Terraform, evidence, asset inventory | ⏳ |
| 5. Document | SSP: system sections + 21 control narratives | ⏳ |
| 6. Plans | Incident Response Plan, Contingency Plan | ⏳ |
| 7. Publish | Case study, walkthrough video | ⏳ |

## Deliverables
Links get added as each item is finished.

| Deliverable | Location |
|---|---|
| System description and roles | [`docs/01-system/`](docs/01-system/) |
| FIPS 199 categorization memo | [`docs/02-categorization/`](docs/02-categorization/) |
| Asset inventory | [`docs/03-inventory/`](docs/03-inventory/) |
| Control selection workbook | [`docs/04-controls/`](docs/04-controls/) |
| System Security Plan | [`docs/05-ssp/`](docs/05-ssp/) |
| Incident Response and Contingency Plans | [`docs/06-plans/`](docs/06-plans/) |
| Diagrams | [`docs/diagrams/`](docs/diagrams/) |
| Evidence (redacted) | [`evidence/`](evidence/) |

## Controls in scope (21, from the 800-53 Rev 5 Moderate baseline)
AC-2 · AC-6 · AC-17 · IA-2 · IA-5 · AU-2 · AU-6 · AU-9 · CM-2 · CM-6 · CM-8 · RA-5 · SI-2 · SI-4 · IR-4 · IR-8 · CP-2 · CP-9 · SC-7 · SC-8 · SC-28

## Tech stack
AWS (Organizations, IAM Identity Center, VPC, EC2, S3, KMS, CloudTrail, Config, GuardDuty, Security Hub, Inspector, Backup) · Terraform · AWS CLI v2 · Python + boto3 · Git / GitHub · draw.io

## Standards used
NIST SP 800-37 Rev 2 (RMF) · FIPS 199 / 200 · SP 800-60 Vol 2 · SP 800-53 Rev 5 and 800-53B · SP 800-18 (SSPs) · SP 800-61 Rev 3 (incident response) · SP 800-34 (contingency planning)

## Repo layout
```
fedlab/
├── README.md            ← you are here
├── progress-log.md      ← dated build journal
├── terraform/           ← infrastructure as code
├── scripts/             ← inventory script
├── docs/
│   ├── glossary.md
│   ├── 01-system/  02-categorization/  03-inventory/
│   ├── 04-controls/  05-ssp/controls/  06-plans/
│   ├── diagrams/        ← .drawio source + .png
│   └── images/          ← redacted screenshots
└── evidence/            ← one folder per control
```

## More
- Build journal: [`progress-log.md`](progress-log.md)
- Terms explained in plain English: [`docs/glossary.md`](docs/glossary.md)
