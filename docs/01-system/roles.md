# Roles and Responsibilities: Nimbridge Intake (NMB-INT1)

> **Lab note:** Nimbridge, Inc. and the Rural Infrastructure Grants Office (RIGO) are fictional, and all names below except Chris Herrera are fictional. In this lab, one person (Chris Herrera) performs or simulates every role below. In a real system, separation of duties requires the AO and System Owner to be different people, so that conflicts of interest cannot influence the authorization decision.

## Role assignments
Nimbridge operates the system. RIGO oversees it, assesses it, and decides whether to authorize it.

| Role | Organization | Person | Key responsibilities | AWS access |
|---|---|---|---|---|
| Authorizing Official (AO) | RIGO (fictional). The agency owns the information and is accountable under FISMA for the risk of using the system, even though Nimbridge operates it. | Dana Whitaker, Deputy Director (fictional) | Reviews the authorization package; formally accepts or rejects the risk of operating the system; signs the authorization decision and sets its conditions. | None |
| System Owner | Nimbridge, Inc. (fictional) | Chris Herrera, Chief Technology Officer | Is accountable for the system's development, operation, and security; approves the SSP and security plans; provides staff and budget to fix security gaps. | None (receives security status from the ISSO) |
| ISSM | RIGO (fictional). Oversees security for all RIGO systems, including contractor-operated ones, and advises the AO. | Marcus Reyes, Information System Security Manager (fictional) | Oversees the security program for RIGO's systems; reviews the SSP and security status reports from the Nimbridge ISSO; advises the AO on risk. | None |
| ISSO | Nimbridge, Inc. (fictional) | Chris Herrera, ISSO | Maintains the SSP and control documentation; reviews Security Hub, GuardDuty, and Inspector findings; collects and organizes control evidence; coordinates incident response and reports security status to the System Owner and the RIGO ISSM. | ISSO read-only account (IAM Identity Center with MFA, planned in Phase 4) |
| System Administrator | Nimbridge, Inc. (fictional) | Chris Herrera, Cloud Engineer | Builds and changes the system through Terraform; manages AWS configuration, patching, and backups; connects to the server only through Session Manager. | `fedlab_chris` (FedLabAdmin permission set, IAM Identity Center with MFA) |
| Security Control Assessor | RIGO (fictional), or an independent assessor RIGO selects | To be assigned in Project 2 | Independently tests whether security controls are implemented and working as described in the SSP. | Read-only account, created in Project 2 |

## Reporting lines
- The Nimbridge ISSO and System Administrator report to the Nimbridge System Owner.
- The Nimbridge ISSO sends security status reports to the RIGO ISSM.
- The RIGO ISSM advises the RIGO AO, who makes the authorization decision.

## Contacts
All contacts are fictional. For incident reporting, see the Incident Response Plan (Phase 6).