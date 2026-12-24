# Resume bullets — ServiceNow GRC GDPR Access Management Policy project

Kimberly Moses · ThinkCloudly IT Auditing & GRC final project, December 2026.
Truthful framing: fictional healthcare case study; policy authored by Kimberly and recorded in ServiceNow GRC in **Draft** state (not published/approved); screenshot is the instructor's instance because ServiceNow PDI holiday maintenance blocked her own instance capture.

## Recommended project entry (pick 2–3 bullets)

**ServiceNow GRC Policy Project — GDPR-Based Access Management Policy** · ThinkCloudly GRC class, Dec 2026

- Authored an 18-section GDPR-Based Access Management Policy (v1.2) for a fictional UK healthcare group, mapping access controls to UK GDPR Articles 5, 6, 9, 24, 25, and 32 for HMS/EHR systems holding special-category patient data.
- Reviewed eight evidence sets (access register, approval records, PAM report, JML report, recertification report, existing security/GDPR policies, compliance assessment) and identified former-employee accounts still active, 3 of 5 privileged accounts without MFA, access granted without manager/system-owner approval, and overdue access reviews (EHR, Payment System, cloud; patient database never reviewed).
- Designed RBAC/least-privilege, privileged-access (MFA, quarterly recertification), joiner–mover–leaver revocation, quarterly access-review, monitoring/escalation, exception/break-glass, and evidence-register requirements, with a corrective-action plan assigning each finding to a responsible team.
- Recorded the policy in ServiceNow GRC Policy and Compliance Management (Draft state; owner CISO, owning group Compliance Managers, parent NIST CSF v2.0 – Data Security) following the Draft → Review → Awaiting approval → Published lifecycle.

## One-line version

- Wrote a GDPR-based access management policy in ServiceNow GRC (Draft) for a healthcare case study — RBAC, PAM/MFA, JML, and quarterly access reviews mapped to GDPR Articles 5/6/9/24/25/32 after evidence review found active former-employee accounts, privileged accounts without MFA, and missing access approvals.

## Skills line additions

ServiceNow GRC (Policy & Compliance) · Policy writing · GDPR (UK) · Access management / RBAC · Privileged access & MFA · Joiner–Mover–Leaver · Access recertification · Evidence review · Corrective-action planning

## Interview talking points

- Why access management is a GDPR control: Article 5 integrity/confidentiality + data minimisation, Article 9 health data, Article 25 by design/default, Article 32 security of processing — least privilege is how you evidence all four.
- Worst findings first: active former-employee EHR/payment accounts and Super Admin without MFA — immediate disable + MFA enforcement before anything else.
- Approval before provisioning: manager confirms need, system owner confirms level, IT implements only on documented approval; no self-approval.
- Quarterly reviews for standard, privileged, third-party, and high-risk patient systems; temporary access expires and is reviewed.
- Honest status: policy is a class project in Draft, not published/approved; screenshot is the instructor's instance due to PDI holiday maintenance — own-instance capture to follow.
