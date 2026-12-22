# Control Selection and Tailoring Rationale

**System:** Nimbridge Intake (FedLab)
**RMF step:** Select (Tasks S-1, S-2)
**Prepared by:** System Owner / ISSO (lab)
**Date:** 2026-12-22
**Version:** 1.0

## 1. Scope statement

The Nimbridge Intake system is categorized Moderate under FIPS 199 (see [FIPS 199 memo](../02-categorization/fips199-memo.md)). The SP 800-53B Moderate baseline contains 287 controls and control enhancements; this lab documents a representative seven: AC-2, IA-2, AU-2, CM-8, SC-7, SC-28, and RA-5. These seven were chosen because together they cover identity and access, logging, inventory, network boundary, data protection at rest, and vulnerability management. Lab implementation limits are listed in the Lab Implementation Scope table in [`system-description.md`](../01-system/system-description.md).

- **AC-2** covers the account lifecycle (create, modify, review, disable, remove) for IAM Identity Center user accounts (administrator and ISSO) and Nimbridge Intake application user accounts.
- **IA-2** requires every organizational user to be uniquely identified and then authenticated with MFA through IAM Identity Center before accessing the system.
- **AU-2** defines which events are logged (CloudTrail management events and Session Manager session logs) and where the records are stored (the dedicated log bucket).
- **CM-8** maintains an accurate inventory of system components: Terraform applies standard tags to every resource, the inventory script reads those tags to produce `inventory.csv`, and AWS Config flags untagged resources.
- **SC-7** monitors and controls traffic at the external boundary through the VPC and a deny-by-default security group that allows inbound HTTP on port 80 only, with no inbound SSH. GuardDuty monitors network activity.
- **SC-28** protects information at rest with AWS KMS encryption of the EBS volume, the S3 data bucket, and the log bucket.
- **RA-5** covers Amazon Inspector vulnerability scanning of the EC2 instance and remediation of findings.

**Source for baseline count:** NIST SP 800-53B, Chapter 3 (control baselines).

## 2. Baseline enhancements and tailoring decisions

| Control | Enhancements in Moderate baseline | In scope for FedLab? | Reason |
|---|---|---|---|
| AC-2 Account Management | AC-2(1), AC-2(2), AC-2(3), AC-2(4), AC-2(5), AC-2(13) | **Yes:** AC-2 base, (1), (3), (4), (5), (13). **N/A:** (2) | (1) IAM Identity Center is the automated account management mechanism. (3) Accounts are disabled when expired, no longer needed, in violation of policy, or inactive. (4) CloudTrail records account creation, modification, enabling, disabling, and removal. (5) Users are logged out after a defined period of inactivity (Identity Center session duration, Session Manager idle timeout). (13) The ISSO disables accounts of users posing significant risk within a defined time. **(2) N/A:** the system does not use temporary or emergency accounts; the break-glass account is a permanent, documented account managed under AC-2 base and IA-2. |
| IA-2 Identification and Authentication (Organizational Users) | IA-2(1), IA-2(2), IA-2(8), IA-2(12) | **Yes:** IA-2 base, (1), (2), (8). **N/A:** (12) | (1)(2) MFA is required for privileged and non-privileged accounts through Identity Center. (8) Authentication is replay-resistant (MFA one-time codes, TLS to Identity Center, AWS Signature Version 4 on API requests); shared with AWS. **(12) N/A:** no PIV credentials are issued in this lab environment. A production deployment would federate Identity Center with the agency identity provider to accept PIV. |
| AU-2 Event Logging | None | **Yes:** AU-2 base | No enhancements are included in the Moderate baseline. |
| CM-8 System Component Inventory | CM-8(1), CM-8(3) | **Yes:** CM-8 base, (1), (3) | (1) The inventory is regenerated after every Terraform change that adds or removes components. (3) AWS Config detects untagged (unauthorized or unmanaged) components. |
| SC-7 Boundary Protection | SC-7(3), SC-7(4), SC-7(5), SC-7(7), SC-7(8) | **Yes:** SC-7 base, (3), (4), (5). **N/A:** (7). **Not selected, risk accepted:** (8) | (3) External access is limited to one internet gateway and one public subnet. (4) The internet gateway is the only external connection; traffic flow rules are documented in the security group and reviewed. (5) The security group denies all inbound traffic by default and allows HTTP on port 80 by exception. **(7) N/A:** no remote devices connect through a VPN; administrator access uses Session Manager. **(8) Not selected:** no authenticated proxy is deployed, for cost reasons (no NAT Gateway or proxy). The requirement applies but is not met; the risk is accepted for the lab, security group egress is limited to HTTPS, and the decision is recorded in the README gap table. |
| SC-28 Protection of Information at Rest | SC-28(1) | **Yes:** SC-28 base, (1) | (1) Cryptographic protection with AWS KMS on the EBS volume, the S3 data bucket, and the log bucket. |
| RA-5 Vulnerability Monitoring and Scanning | RA-5(2), RA-5(5), RA-5(11) | **Yes:** RA-5 base, (2), (5), (11) | (2) Amazon Inspector updates its vulnerability data automatically; shared with AWS. (5) Inspector scans with privileged access through the SSM Agent and instance role; shared with AWS. (11) A public disclosure channel is provided through `SECURITY.md` in the public repository. |

## 3. Tailoring summary

| Decision | Enhancements |
|---|---|
| Selected | 15 enhancements + 7 base controls |
| Not Applicable | AC-2(2), IA-2(12), SC-7(7) |
| Not selected, risk accepted | SC-7(8) |

Organization-defined parameter values are set in Phase 3.2. Responsibility (inherited, shared, customer) is assigned in Phase 3.3.