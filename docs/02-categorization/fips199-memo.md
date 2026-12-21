# FIPS 199 Security Categorization: Nimbridge Intake (NMB-INT1)

> **Lab / portfolio project.** Nimbridge, Inc. and the Rural Infrastructure Grants Office (RIGO) are fictional. All data is synthetic. This is not a real authorization or FedRAMP package.

**System:** Nimbridge Intake (NMB-Intake) · **Unique ID:** NMB-INT1 · **Service model:** SaaS on AWS (us-east-1) · **Operational status:** Under Development
**Version:** 1.0 · **Date:** December 21, 2026 · **Status:** Approved (simulated)
**Source:** NIST SP 800-60 Vol 2 Rev 1 (Aug 2008), the current final version. Rev 2 exists only as an initial working draft (Jan 2024).

## Mission
RIGO (fictional) awards grants that fund rural infrastructure projects. Nimbridge Intake supports RIGO's applicant customer-service function: it receives questions from prospective applicants and routes them to RIGO staff for a response. It does not accept, review or score grant applications, and no award decisions or payments pass through it.

## Points of Contact

| Role | Name | Organization | Categorization responsibility |
|---|---|---|---|
| Authorizing Official (AO) | Dana Whitaker, Deputy Director | RIGO (fictional) | Approves the security categorization |
| Information Owner (IO) | Mr. Smith, Program Manager, Applicant Services | RIGO (fictional) | Owns applicant information; confirms information types and protection needs |
| ISSM | Marcus Reyes | RIGO (fictional) | Reviews the categorization and advises the AO |
| System Owner | Chris Herrera, CTO | Nimbridge, Inc. (fictional) | Prepares and maintains the categorization |
| ISSO | Chris Herrera | Nimbridge, Inc. (fictional) | Maintains the system's security posture per the approved categorization |

## Data Inventory

| ID | Data | About who/what | Where it lives | Lab status |
|---|---|---|---|---|
| INV-01 | Applicant inquiry data (name, email, phone, question, uploaded documents) | Members of the public | S3 data bucket | Simulated (synthetic) |
| INV-02 | Inquiry handling records (status, staff notes, replies) | Applicants and RIGO staff | Not built | Not built |
| INV-03 | Public web page content | RIGO grant programs | EC2 web server | Built |
| INV-04 | Authentication data (passwords, MFA, session tokens) | Administrators | IAM Identity Center; SSO token cache on admin laptop | Built |
| INV-05 | Audit logs (CloudTrail API calls, sign-in events, Session Manager sessions) | Administrator actions | CloudTrail log bucket (also stores Session Manager session logs) | Built |
| INV-06 | Security findings and alert summaries | System weaknesses and threats | Security Hub, GuardDuty, Inspector; SNS to ISSO inbox | Built |
| INV-07 | Server software and configuration (EC2 disk and backups) | The system itself | EBS volume; AWS Backup vault | Built |
| INV-08 | Infrastructure code and security documentation (Terraform, SSP, diagrams) | The system itself | GitHub repository and admin laptop | Built |

## Information Type Mapping (SP 800-60 Vol 2 Rev 1)

| Inventory item | SP 800-60 information type | NIST provisional C / I / A | Why this type fits |
|---|---|---|---|
| INV-01 Applicant inquiry data | C.2.6.1 Customer Services | Low / Low / Low | Applicant questions are part of providing and managing the delivery of information and support to RIGO's customers. |
| INV-02 Inquiry handling records | C.2.6.1 Customer Services | Low / Low / Low | Status, staff notes and replies record how RIGO delivers that support to each applicant. |
| INV-03 Public web page content | C.2.6.3 Product Outreach | Low / Low / Low | The page promotes RIGO's grant programs to the general public to raise awareness and attract applicants. |
| INV-04 Authentication data | C.3.5.4 IT Infrastructure Maintenance | Low / Low / Low | The type explicitly includes password files and access settings that secure the system. |
| INV-05 Audit logs | C.3.5.8 System and Network Monitoring | Moderate / Moderate / Low | The type covers security operations, including intrusion monitoring and auditing. |
| INV-06 Security findings + alerts | C.3.5.8 System and Network Monitoring | Moderate / Moderate / Low | Findings and alerts are security-monitoring output about the system's weaknesses and threats. |
| INV-07 Server software + configuration | C.3.5.4 IT Infrastructure Maintenance | Low / Low / Low | The type covers operating systems, application software, servers, and hardware/software configuration settings. |
| INV-08a Infrastructure code (Terraform) | C.3.5.4 IT Infrastructure Maintenance | Low / Low / Low | Terraform defines configuration settings and network access rules, i.e. documentation that affects access to the system. |
| INV-08b Security documentation (SSP, diagrams) | C.3.5.5 Information Security | Low / Moderate / Low | The SSP and diagrams define the system's security policies, procedures and controls. |

The full SP 800-60 Vol 2 Rev 1 catalog was reviewed. D.23.1 Federal Grants (Non-State) and D.25.2 Project/Competitive Grants were considered and rejected: the system handles questions about grants, not grant applications, awards or payments.

## Impact Ratings by Information Type

Ratings reflect potential harm to RIGO's operations and assets and to individuals (applicants), assessed before security controls are applied (FIPS 199; SP 800-60 Vol 1, Steps 2–3).

### C.2.6.1 Customer Services (INV-01, INV-02): provisional L / L / L → final M / M / L
- **C = Moderate (raised):** Applicant PII (names, contact details, uploaded documents) is protected by the Privacy Act of 1974. NIST's special factor for this type, with C.2.8.9 Personal Identity and Authentication as the reference level, supports Moderate: unauthorized disclosure could harm applicants and violate the Privacy Act.
- **I = Moderate (raised):** Altered applicant inquiry data or handling records would degrade RIGO's ability to give applicants accurate answers about its grant programs.
- **A = Low (no adjustment):** Delays in accessing inquiry data slow down processing but do not stop RIGO's operations.

### C.2.6.3 Product Outreach (INV-03): provisional L / L / L → final L / M / L
- **C = Low (no adjustment):** The public web page holds no sensitive data that is not already public.
- **I = Moderate (raised):** Per NIST's special factor for false or misleading information, altered page content can mislead applicants and cause a loss of trust in RIGO.
- **A = Low (no adjustment):** An outage delays access to public program information but does not stop RIGO's operations.

### C.3.5.4 IT Infrastructure Maintenance (INV-04, INV-07, INV-08a): provisional L / L / L → final M / M / L
- **C = Moderate (raised):** NIST sets this type's impact by the information processed through the infrastructure. Leaked authentication data, server configuration or Terraform code can lead to applicant PII being compromised.
- **I = Moderate (raised):** Unauthorized changes to credentials, server software and configuration, or Terraform files can give an attacker admin control and hide a compromise, leading to PII exposure.
- **A = Low (no adjustment):** Downtime does not directly impact RIGO's operations or compromise PII.

### C.3.5.5 Information Security (INV-08b): provisional L / M / L → final M / M / L
- **C = Moderate (raised):** Exposed security documents reveal security settings and known control gaps that can help an attacker compromise PII. Real SSPs are normally restricted (e.g., marked CUI). *Lab note: this repository is public by design; it describes a fictional lab with synthetic data and contains no secrets.*
- **I = Moderate (no adjustment):** An altered SSP that no longer matches the real system could mislead the AO and assessors about its security.
- **A = Low (no adjustment):** Unavailability does not directly impact RIGO's operations or compromise PII.

### C.3.5.8 System and Network Monitoring (INV-05, INV-06): provisional M / M / L → final M / M / L (no adjustment)
- **C = Moderate:** Exposed audit logs and security findings reveal the architecture, admin identities, IP addresses and vulnerabilities, which contributes to exposing PII.
- **I = Moderate:** Altered logs or findings cause a lack of intrusion detection, so a compromise of PII could go unnoticed.
- **A = Low:** Unavailability does not hinder RIGO's operations or directly impact PII.

## System Security Categorization

| Information type | C | I | A |
|---|---|---|---|
| C.2.6.1 Customer Services | Moderate | Moderate | Low |
| C.2.6.3 Product Outreach | Low | Moderate | Low |
| C.3.5.4 IT Infrastructure Maintenance | Moderate | Moderate | Low |
| C.3.5.5 Information Security | Moderate | Moderate | Low |
| C.3.5.8 System and Network Monitoring | Moderate | Moderate | Low |
| **High-water mark** | **Moderate** | **Moderate** | **Low** |

SC Nimbridge Intake = {(confidentiality, Moderate), (integrity, Moderate), (availability, Low)}

**System-level adjustments considered (SP 800-60 Vol 1; NIST RMF Categorize FAQ):**
- **Aggregation: none.** Even in bulk, applicant contact details and questions would cause serious, not severe, harm; the system collects no SSNs or financial account numbers.
- **Critical system functionality: none.** No other system connects to or depends on Nimbridge Intake (no interconnections).
- **Extenuating circumstances: none.** The system is public-facing, but its function (answering applicant questions) is not time-critical or safety-related.

**Overall security categorization: MODERATE.** Confidentiality and integrity are Moderate because the system stores and processes applicant PII protected by the Privacy Act of 1974 and supports RIGO's applicant customer-service function. This categorization selects the NIST SP 800-53B Moderate control baseline. This lab documents a representative subset of seven controls from that baseline.
## Privacy Considerations
INV-01 and INV-02 contain personally identifiable information (PII). In a real deployment, RIGO's privacy office would complete a Privacy Threshold Analysis (PTA) and, if required, a Privacy Impact Assessment (PIA). These are outside the scope of this lab.

## Review and Approval (SIMULATED)

> *Lab exercise. This approval is simulated; no real authorization has been granted.*

**MEMORANDUM FOR:** Chris Herrera, System Owner, Nimbridge Intake
**FROM:** Dana Whitaker, Authorizing Official, Rural Infrastructure Grants Office (fictional)
**SUBJECT:** Approval of FIPS 199 Security Categorization for Nimbridge Intake (NMB-INT1)

I have reviewed the FIPS 199 security categorization for Nimbridge Intake, version 1.0, dated December 21, 2026. I approve the overall security categorization of **MODERATE**, based on Confidentiality: Moderate, Integrity: Moderate, Availability: Low.

The System Owner will review this categorization at least annually, and whenever an information type is added to or removed from the system (for example, a new feature that collects additional applicant data), and will resubmit any change for my approval. This memorandum approves the security categorization only; it is not an authorization to operate.

| | Name | Role | Signature | Date |
|---|---|---|---|---|
| Approved | Dana Whitaker | Authorizing Official | /s/ (simulated) | 2026-12-21 |
| Concurred | Marcus Reyes | ISSM | /s/ (simulated) | 2026-12-21 |
| Concurred | <IO NAME> | Information Owner | /s/ (simulated) | 2026-12-21 |

## References
- FIPS 199, *Standards for Security Categorization of Federal Information and Information Systems* (February 2004)
- NIST SP 800-60 Vol 1 Rev 1 and Vol 2 Rev 1, *Guide for Mapping Types of Information and Information Systems to Security Categories* (August 2008)
- NIST SP 800-37 Rev 2, *Risk Management Framework* (December 2018): Tasks C-2 and C-3
- NIST RMF Quick Start Guide, *Categorize Step FAQs* (2021)
- Privacy Act of 1974, 5 U.S.C. § 552a

## Record of Changes

| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-18 | Draft: data inventory, information types, ratings, system categorization | Chris Herrera |
| 1.0 | 2026-12-21 | Points of contact, privacy note, references, simulated AO approval | Chris Herrera |