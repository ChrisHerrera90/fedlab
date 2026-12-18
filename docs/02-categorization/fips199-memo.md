# FIPS 199 Security Categorization: Nimbridge Intake (NMB-INT1)

> **Lab / portfolio project.** Nimbridge, Inc. and the Rural Infrastructure Grants Office (RIGO) are fictional. All data is synthetic. This is not a real authorization or FedRAMP package.

**Status:** DRAFT (step 2.1 complete; ratings pending)
**Source:** NIST SP 800-60 Vol 2 Rev 1 (Aug 2008), the current final version. Rev 2 exists only as an initial working draft (Jan 2024).

## Mission
RIGO (fictional) awards grants that fund rural infrastructure projects. Nimbridge Intake supports RIGO's applicant customer-service function: it receives questions from prospective applicants and routes them to RIGO staff for a response. It does not accept, review or score grant applications, and no award decisions or payments pass through it.

## Data Inventory

| ID | Data | About who/what | Where it lives | Lab status |
|---|---|---|---|---|
| INV-01 | Applicant inquiry data (name, email, phone, question, uploaded documents) | Members of the public | S3 data bucket | Simulated (synthetic) |
| INV-02 | Inquiry handling records (status, staff notes, replies) | Applicants and RIGO staff | Not built | Not built |
| INV-03 | Public web page content | RIGO grant programs | EC2 web server | Built |
| INV-04 | Authentication data (passwords, MFA, session tokens) | Administrators | IAM Identity Center; SSO token cache on admin laptop | Built |
| INV-05 | Audit logs (CloudTrail API calls, sign-in events, Session Manager sessions) | Administrator actions | CloudTrail log bucket; Session Manager log location set in Phase 3 | Built |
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