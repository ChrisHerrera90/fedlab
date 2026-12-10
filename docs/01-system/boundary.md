# Authorization Boundary: Nimbridge Intake (NMB-INT1)

> **Lab note:** Nimbridge, Inc. and RIGO are fictional. This is a portfolio lab, not a production system, an ATO, or FedRAMP experience. Design version 0.1, 2026-12-10.

## 1. Boundary summary
The Nimbridge Intak authorization boundary includes the AWS services Niumbridge configures in its dedicated fedlab account in the us-east-1 region. This includes AWS IAM Identity Center and AWS Organizations in the NImbridge management account since these services control who has access to the system. AWs provides and secures the data centers, hardware, and virtualization layer. The AWS inheritance will also follow FedRAMP authorization. The laptop used to administer to the AWS account, GitHub repo, the ISSO's (fictional) email inbox, and all users and their devices sit outside the boundary and are managed as external services and users. 

## 2. Components inside the boundary
| Component | AWS account | Purpose |
|---|---|---|
| Amazon EC2 web server (Amazon Linux 2023 and installed software) | fedlab | Serves the public web page |
| VPC, public subnet, security group | fedlab | Isolated network; allows only inbound web traffic |
| Amazon S3 data bucket + AWS KMS key | fedlab | Stores encrypted request records and documents |
| AWS CloudTrail + log bucket | fedlab | Records administrative activity |
| AWS Config, Security Hub CSPM, GuardDuty, Inspector | fedlab | Configuration tracking, compliance checks, threat detection, vulnerability scanning |
| Amazon CloudWatch alarm + Amazon SNS topic | fedlab | Sends security alerts to the ISSO |
| AWS Systems Manager Session Manager | fedlab | Administrator access to the server without SSH |
| AWS Backup plan and vault | fedlab | Scheduled backups of the server's storage volume |
| AWS IAM Identity Center + AWS Organizations | Management | Administrator identities, MFA, and account permissions. Only these two services in the management account are inside the boundary. |

## 3. Inherited from AWS
Data centers, physical security, hardware, and the virtualization layer are provided by AWS and covered by AWS's own FedRAMP authorization for its US East/West regions (Class C - Moderate). Nimbridge is responsible for how it configures each AWS service it uses.

## 4. External services and users (outside the boundary)
| Item | What it does for the system | Risk | How the risk is managed |
|---|---|---|---|
| Administrator laptop | Used to administer FedLab through the AWS CLI and console | A compromised device could be used to reach the system | MFA on every sign-in; short-lived SSO credentials; no stored AWS access keys |
| GitHub repository | Stores the Terraform code that defines the system's baseline configuration | An unauthorized code change could alter the system | 2FA on; changes reach AWS only when the System Administrator runs Terraform; no secrets stored in the repository |
| ISSO email inbox | Receives SNS security alerts | Missed or exposed alerts | Alerts contain no applicant data |
| Public users, browsers, and the internet | Reach the public web page | Untrusted traffic | Security group allows inbound web traffic only |
| RIGO staff devices | Would access the application (not built in the lab) | Compromised agency endpoint | Managed by RIGO under its own policies |

## 5. Not relevant to the boundary
- Budget alerts and billing in the management account: cost tracking only, with no effect on the system's security.

## 6. Interconnections
None. No other authorized system connects directly to Nimbridge Intake. RIGO staff and the public connect as users, not as systems.

## 7. Evidence for management-account components
The ISSO read-only account receives read-only access in the management account, limited to IAM Identity Center and AWS Organizations, so evidence for those components can be collected without administrator rights (planned in Phase 4).

## 8. Related documents
- System description: `system-description.md`
- Boundary and data-flow diagrams: `../diagrams/` (step 1.4)