# System Description: Nimbridge Intake

> > **Lab disclaimer:** Nimbridge, Inc. and the Rural Infrastructure Grants Office (RIGO) are fictional. This is a portfolio lab built on a personal AWS account with synthetic data only. It is not a production system, an ATO, or FedRAMP experience.

| Field | Value |
|---|---|
| Document version | 0.1 (design version) |
| Date | 2026-12-01 |
| Prepared by | ISSO, Nimbridge, Inc. (fictional) |

## 1. System identification
| Field | Value |
|---|---|
| System name | Nimbridge Intake |
| Abbreviation | NMB-Intake |
| Unique identifier | NMB-INT1 |
| System owner organization | Nimbridge, Inc. (fictional) |
| Customer agency | Rural Infrastructure Grants Office (RIGO) (fictional) |
| Operational status | Under Development |
| Service model | SaaS |
| Deployment model | Public Cloud AWS |
| Hosting provider | AWS us-east-1 |

## 2. Purpose
The fictional Rural Infrastructure Grants Office (RIGO) is constantly receiving a high volume of inquiries from rural communities applying for infrastructure grants. At the moment, these inquiries arrive by email and phone, creating an inefficient means to effectively track and respond to these inquiries in a timely manner. Nimbridge Intake provides applicants a single web page that allows them to submit qusstions, supporting documentats and stores them in encrypted cloud storage. RIGO employees have one convenient place to sort and review these inquiries. The result is faster processing times and a simple method to track all pending questions for grants.

## 3. How the system works
Step 1 - A person or entity accesses the Nimbridge Intake form through a web page and submits a grant information request. Data such as contact details, questions, and optional supporting documents can be submitted via this intake tool.

Step 2 - Once submitted, Nimbridge's web server (hosted in AWS) recieves and stores the request in an encrypted S3 bucket that is blocked from public access.

Step 3 - RIGO staff can then sign into their own private account into the Nimbridge Intake tool and are able to review, sort, and respond to the applicant's request.

Step 4 - Nimbridge administrators manage the system through AWS IAM Identity Center with MFA and connect to the server through AWS Systems Manager Session Manager. No direct server login (SSH) is allowed.

Step 5 - AWS security services continously monitor and record all administrative activity across all users and groups, track configuration changes, and scan for any threats and vulnerabilities. Any alerts generated are emails to the Nimbridge ISSO.

Step 6 - The web server's storage volume is backed up on a set schedule so the system can be restored in the event of a failure. 

*In the lab, steps 1–2 are simulated (synthetic data are loaded into storage by an administrator script) and step 3 is not built. See Section 7.*

## 4. Users
| User group | Internal / External | Privilege | How they access the system | Lab status |
|---|---|---|---|---|
| System administrator | Internal (Nimbridge) | Privileged | AWS IAM Identity Center with MFA | Built |
| ISSO (read-only reviewer) | Internal (Nimbridge) | Non-privileged (read-only) | AWS IAM Identity Center with MFA | Planned (Phase 4) |
| RIGO agency staff | External (agency) | Non-privileged | Nimbridge Intake web application login | Not built |
| Public applicants | External (public) | No login | Public web page | Simulated |

## 5. Information the system handles
All data in this lab is synthetic data. No real personal information is used.

- **Applicant contact information:** name, email address, phone number.
- **Request content:** the applicant's question, the grant program, and the community or project name.
- **Supporting documents:** files applicants attach, such as draft budgets or project maps.
- **Request tracking information:** request ID, status, dates, assigned staff member, and staff responses.
- **System and security logs:** records of administrative actions, configuration changes, and security findings.
- **System configuration information:** infrastructure code, settings, and the component inventory.
- **Backups:** copies of the server's storage volume.

## 6. Major components (design version)
- **Virtual private cloud (VPC) with one public subnet:** the isolated private network the system runs in.
- **Security group:** a virtual firewall that allows only inbound web traffic. Remote login ports such as SSH (22) are closed.
- **Web server (Amazon EC2, Amazon Linux 2023):** serves the public web page. Its disk is encrypted, it requires the more secure instance metadata service (IMDSv2), and it uses an assigned role instead of stored passwords or keys.
- **AWS Systems Manager Session Manager:** gives administrators a logged, browser- or CLI-based connection to the server without opening SSH.
- **Data storage (Amazon S3 + AWS KMS key):** stores request records and documents. Encrypted with a Nimbridge-managed key, blocked from public access, and versioned so changes can be undone.
- **AWS CloudTrail + dedicated log bucket:** records every administrative action in the AWS account, with file validation to detect tampering.
- **AWS Config (configuration recorder):** records each resource's configuration and tracks changes over time. It also supplies the configuration data that AWS Security Hub's checks rely on.
- **AWS Security Hub CSPM (NIST SP 800-53 Rev. 5 standard):** continuously checks resources against NIST SP 800-53 Rev. 5 security controls, scores the results, and gathers findings from Amazon GuardDuty and Amazon Inspector in one place.
- **Amazon GuardDuty:** watches account and network activity for signs of threats.
- **Amazon Inspector:** scans the web server for software vulnerabilities.
- **Amazon CloudWatch alarm + Amazon SNS:** sends email alerts to the ISSO when a defined security event occurs.
- **AWS Backup:** backs up the web server's storage volume on a set schedule.
- **AWS IAM Identity Center:** administrator sign-in with MFA, managed from the Nimbridge management account.

## 7. Lab implementation scope
| Feature | Lab status | Notes |
|---|---|---|
| Public web page | Built | Served from one EC2 instance |
| Request submission | Simulated | Synthetic request records are loaded into S3 by an administrator script |
| RIGO staff review and login | Not built | Application-level user accounts are out of lab scope; treated as a known gap |
| Administrative access | Built | IAM Identity Center with MFA; SSM Session Manager (no SSH) |
| Storage, logging, monitoring, backup | Built | See Section 6 |

## 8. Related documents
- Roles and responsibilities: `roles.md`
- Authorization boundary and data flows: `../diagrams/`
- Security categorization (FIPS 199): `../02-categorization/fips199-memo.md`