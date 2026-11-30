# Progress Log

Dated build journal for FedLab (lab / portfolio project; Nimbridge and RIGO are fictional). Account IDs, ARNs and emails are redacted.

---

## 2026-11-27 · Phase 0: CLI SSO + repo
**Finished**
- Connected the AWS CLI to the FedLab account through IAM Identity Center (SSO profile `fedlab`, FedLabAdmin role, us-east-1). Verified with `aws sts get-caller-identity`. No long-term access keys on the laptop.
- Created this public repo, the folder skeleton for all 3 projects, and a `.gitignore` that blocks Terraform state, secrets and unredacted captures (`local/`).
- Tested the `.gitignore` with decoy files (`git check-ignore -v`): both were blocked. First commit pushed.

**Evidence added:** none in the repo yet (evidence collection starts in Phase 4).
**Blockers:** none.
**Next:** README, glossary, progress log, then Phase 0 wrap-up.
**Hours:** _

---

## 2026-11-26 · Phase 0: access review + tools
**Finished**
- Access review of the original (management) account:
  - Found a dormant admin IAM user from an old project: console access **without MFA**, last sign-in about a year ago, 2 access keys last used 156 and 519 days ago. Deactivated the keys, then deleted the user, its admin group and the leftover lab roles.
  - The IAM credential report showed my own break-glass admin had **MFA off** and an **active access key**. Turned MFA on and deactivated the key.
  - Lesson: verify with the credential report, not with memory.
- Installed tools: AWS CLI v2, Git, Python + boto3, VS Code extensions (Terraform, draw.io, Markdown, Python). Deleted the old local AWS credentials file.

**Evidence added:** none in the repo (screenshots kept locally, unredacted).
**Blockers:** an old 32-bit Terraform (1.11.4) runs instead of the new install. Carried over: fix before Phase 4.1.
**Next:** CLI SSO profile, repo.
**Hours:** _

---

## 2026-11-25 · Phase 0: account guardrails + identity
**Finished**
- Root user: MFA confirmed, no access keys.
- Budget `fedlab-monthly` ($50) with alerts at $10 / $25 / $50 actual and a forecast alert.
- Swept and terminated leftover bootcamp resources (idle public IP, stopped instance, unused KMS key and others).
- Created an AWS Organization and a dedicated **FedLab member account**, a clean authorization boundary with fresh service trials.
- Enabled centralized root access management: the FedLab account has **no root credentials**.
- Set up IAM Identity Center (single-Region, AWS-owned key), with MFA required at every sign-in, a `fedlab-admins` group and 2 permission sets (admin on FedLab, read-only billing on the management account).
- First access review: removed an unplanned permission assignment on the FedLab account.

**Evidence added:** none in the repo.
**Blockers:** none.
**Next:** finish the management-account cleanup, install tools.
**Hours:** _

---

## 2026-11-23 · Kickoff
**Finished**
- Defined the 3-project plan and the fictional scenario: Nimbridge, Inc. (SaaS provider) and RIGO (federal customer), synthetic data only.
- Set the schedule: 2 hours every morning, weekends included. Project 1 due Dec 31, 2026.

**Evidence added:** none.
**Blockers:** none.
**Next:** Phase 0, securing the AWS account.
**Hours:** _
