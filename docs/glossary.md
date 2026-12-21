# Glossary

Plain-English definitions, added as each term first comes up in the project.

## AWS accounts and identity
| Term | Plain definition | First used |
|---|---|---|
| Access key | A permanent password for programs (not people). If it leaks, anyone can use the account. | Phase 0 |
| Access portal | The web page where you sign in once with MFA and choose which AWS account and role to use. | Phase 0 |
| AWS Organizations | A free AWS service that groups several AWS accounts under one bill and one set of rules. | Phase 0 |
| Break-glass account | An emergency-only login, kept locked away and used only when normal access fails. | Phase 0 |
| Centralized root access management | An IAM feature that removes all root credentials from member accounts, so nobody can sign in as root there. | Phase 0 |
| Credential report | A downloadable IAM spreadsheet showing every user's password, MFA and access key status. It's the standard tool for an access review. | Phase 0 |
| IAM Identity Center | AWS's central login service: one username and MFA gives access to many accounts. Also called AWS SSO. | Phase 0 |
| Management account | The account that runs an AWS organization and pays the bill. | Phase 0 |
| Member account | A separate, isolated account inside an organization. FedLab lives in one. | Phase 0 |
| MFA (multi-factor authentication) | A second proof of identity beyond your password, such as a code from an app or a passkey. | Phase 0 |
| OrganizationAccountAccessRole | An admin role AWS creates in new member accounts so the management account can get in. Treat it as an emergency door. | Phase 0 |
| Permission set | A reusable bundle of permissions you attach to a user or group for a specific account. | Phase 0 |
| Privileged root action | A root-level task run on a member account from the management account, short-lived and logged, without ever signing in as root. | Phase 0 |
| Root user | The login tied to an AWS account's email address. It can do anything and no policy can limit it. | Phase 0 |
| Deployment model | Where the cloud runs and who shares it, e.g., public cloud (AWS commercial regions) vs. government cloud (AWS GovCloud). | Phase 1 |
| Operational status | A system's life-cycle stage per NIST SP 800-18: Operational, Under Development, or Undergoing a Major Modification. | Phase 1 |
| Privileged user | A user who can change the system itself (configuration, accounts, security settings), not just use it. | Phase 1 |
| Service model | What the cloud provider manages for the customer: SaaS (the customer just uses the app), PaaS, or IaaS (the customer manages more). | Phase 1 |
| System description | The SSP section that explains what a system is, what it's for, who uses it, and how it's deployed, written for someone who has never seen it. | Phase 1 |
| Unique identifier | A short code an agency assigns to track a system in its inventory (FedLab's is NMB-INT1). | Phase 1 |

## Cost
| Term | Plain definition | First used |
|---|---|---|
| AWS Budget | A spending threshold that emails you when actual or forecast cost passes it. | Phase 0 |
| Consolidated billing | Every account in an organization rolls up to one bill. | Phase 0 |
| Public IPv4 address / Elastic IP | A public internet address AWS rents out by the hour, even when it sits unused. | Phase 0 |

## Command line
| Term | Plain definition | First used |
|---|---|---|
| boto3 | The Python library for talking to AWS. | Phase 0 |
| PATH | The list of folders Windows searches when you type a command. New installs show up only in new terminal windows. | Phase 0 |
| Profile (AWS CLI) | A named set of CLI settings (account, role, region). Ours is called `fedlab`. | Phase 0 |
| SSO session | Your Identity Center login from the CLI. While it's valid, the CLI gets fresh temporary credentials automatically. | Phase 0 |
| STS (Security Token Service) | The AWS service that hands out temporary credentials. `get-caller-identity` asks it "who am I right now?" | Phase 0 |
| winget | Windows' built-in package installer: one command installs or updates a program. | Phase 0 |

## Git and GitHub
| Term | Plain definition | First used |
|---|---|---|
| Clone | Download a copy of a GitHub repo to your computer, already linked so you can send changes back. | Phase 0 |
| Commit | A saved snapshot of changes, with a message explaining what changed. | Phase 0 |
| `.gitignore` | A list of file patterns Git refuses to track. It keeps secrets and state files out of GitHub. | Phase 0 |
| `.gitkeep` | An empty placeholder file. Git doesn't track empty folders, so this keeps the folder visible. | Phase 0 |
| Noreply email | A GitHub-provided address used on commits so your real email stays private. | Phase 0 |
| Push | Upload your local commits to GitHub. | Phase 0 |
| Repository (repo) | A project folder that Git tracks, with its full history of changes. | Phase 0 |
| Staging (`git add`) | Choosing which changes go into the next commit, like packing a box before sealing it. | Phase 0 |

## RMF roles and documents

| Authorizing Official (AO) | The senior official who formally accepts the risk of operating a system and signs the ATO. | Phase 1 |
| ISSM (Information System Security Manager) | Oversees the security program and the ISSOs across multiple systems. | Phase 1 |
| ISSO (Information System Security Officer) | The hands-on security lead for one system: keeps the SSP current, reviews findings, collects evidence. | Phase 1 |
| Security Control Assessor (SCA) | An independent reviewer who tests whether security controls are implemented and working as described. | Phase 1 |
| Separation of duties | Splitting key tasks between different people so no one person can both perform a risky action and approve it. | Phase 1 |
| System Owner | The person responsible for a system's development, operation, and overall security. | Phase 1 |
| Authorization boundary | The line around everything the AO is authorizing: the components the system owner manages and is accountable for. | Phase 1 |
| External service | Something outside the boundary that the system depends on or sends data to, documented with its risk but not authorized as part of the system. | Phase 1 |
| Inherited control | Protection provided by another party underneath the system (e.g., AWS data centers and hardware) and covered by that party's own authorization. | Phase 1 |
| Interconnection | A direct connection between two authorized systems with separate boundaries; requires a formal agreement. | Phase 1 |
| Shared control | A control split between two parties, e.g., AWS runs the service and the system owner configures it. | Phase 1 |

## Phase 2: Categorize
| Term | Plain definition | First used |
|---|---|---|
| Categorize (RMF step 2) | The RMF step where you decide how much harm a system could cause if its information were compromised. | Phase 2 |
| Security categorization | The formal Low / Moderate / High rating of a system, based on the information it holds. | Phase 2 |
| FIPS 199 | The federal standard that defines how to rate information and systems as Low, Moderate or High impact. | Phase 2 |
| Security objectives (C/I/A) | Confidentiality (keep it secret), Integrity (keep it accurate), Availability (keep it reachable). Each is rated separately. | Phase 2 |
| Information type | A category of information (for example, customer service records) defined by NIST or the agency, used as the unit you rate. | Phase 2 |
| SP 800-60 | NIST's guide (Vol 1) and catalog (Vol 2) of federal information types, with suggested impact levels for each. | Phase 2 |
| Impact level | How bad the harm would be (Low = limited, Moderate = serious, High = severe or catastrophic) if C, I or A were lost. | Phase 2 |
| Potential impact (FIPS 199) | The harm that losing C, I or A would cause to the agency's operations, the agency's assets, or individuals. It is rated for the agency that owns the information, not for the contractor running the system. | Phase 2 |
| High-water mark | The rule that a system's overall rating equals the highest rating of any information type it holds. | Phase 2 |
| Data inventory | A list of every kind of data a system holds or moves: what it is, who it's about, and where it lives. It is the input to security categorization. | Phase 2 |
| Mission-based information type | Information tied to an agency's core public job (e.g., awarding grants). Listed in SP 800-60 Vol 2, Appendix D. | Phase 2 |
| Management and support information type | Information from back-office functions every agency has (e.g., customer service, IT security). Listed in SP 800-60 Vol 2, Appendix C. | Phase 2 |
| Provisional impact level | NIST's suggested starting C/I/A rating for an information type in SP 800-60 Vol 2. You adjust it, with written justification, to fit your system. | Phase 2 |
| Special factor (SP 800-60) | A note in each NIST information type explaining when to raise or lower its provisional rating (e.g., Privacy Act data raises confidentiality). | Phase 2 |
| Impact adjustment | Changing an information type's provisional C/I/A rating to fit your system, with a written justification. | Phase 2 |
| SC notation | The FIPS 199 way of writing a rating: SC <type> = {(confidentiality, L/M/H), (integrity, L/M/H), (availability, L/M/H)}. | Phase 2 |
| Information Owner (IO) | The agency official who owns a type of information and sets how it must be protected. The System Owner gets protection requirements from the IO. | Phase 2 |
| Authentication data | Secrets that prove identity: passwords, MFA devices, session tokens. If they leak, someone can impersonate a user. | Phase 2 |
| Security finding | A possible weakness or threat flagged by a tool (e.g., GuardDuty, Security Hub). It is not yet confirmed as an incident. | Phase 2 |
| Security incident | An event that actually threatens or harms a system's confidentiality, integrity or availability, confirmed through analysis. | Phase 2 |
| PTA (Privacy Threshold Analysis) | A short agency questionnaire that decides whether a system handles PII and whether a full PIA is needed. | Phase 2 |
| PIA (Privacy Impact Assessment) | An agency's detailed analysis of how a system collects, uses and protects PII, and the privacy risks involved. | Phase 2 |