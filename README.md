# ServiceNow GRC Policy Project — GDPR-Based Access Management Policy 1.2

**Kimberly Moses** · ThinkCloudly IT Auditing & GRC class — final project, December 2026
LinkedIn: https://www.linkedin.com/in/kimberly-moses-05aa7587 · GitHub: https://github.com/kimberlymoses-cloud

> Class project using a fictional healthcare case study. This is not employment at, or a real policy adopted by, the case organisation, and the policy was not published or approved — it is shown in **Draft** state.

## Overview

For the final ThinkCloudly project, I wrote a **GDPR-Based Access Management Policy (version 1.2)** for the fictional case organisation **MedCare / Medicare UK Healthcare Group** (the case materials use both names), a London-based healthcare group operating three hospitals and five outpatient clinics. Its Hospital Management System (HMS), Electronic Health Records (EHR), Patient Portal, and Laboratory Management System process personal data and special-category health data — names, addresses, NHS numbers, medical histories, prescriptions, diagnoses, and lab results — protected under UK GDPR and the Data Protection Act 2018. Management had received reports of unusual login activity and potential exposure of patient information.

## What I reviewed

I worked from the case evidence pack — eight document sets:

1. User Access Management Register
2. User Access Request and Approval Records
3. Privileged Access Management (PAM) Review Report
4. Joiner–Mover–Leaver (JML) Access Report
5. Periodic User Access Review and Recertification Report
6. Existing Information Security Management Policy (last reviewed 2023)
7. Existing GDPR / Data Protection Policy
8. GDPR Compliance Assessment Report, 2025–2026 semi-annual review

## Key findings from the evidence

- **Former-employee accounts still active** — e.g. MED004 (former employee, EHR access enabled) and terminated employees EMP101/EMP103 whose EHR and Payment System accounts were never disabled.
- **Privileged accounts without MFA** — 3 of 5 sampled privileged accounts (ADM001 EHR Super Admin, ADM003 Payment System Database Admin, ADM005 EHR Database Admin) had MFA disabled and were not reviewed; others were pending/incomplete recertification or held excessive permissions.
- **Access granted without approval** — requests pending or missing manager/system-owner approval (AR001, AR003–AR005), including privileged HMS Admin access granted before approval, and admin access with no documented business justification.
- **Excessive, role-misaligned permissions** — Administration with HMS Admin, Nursing and Reception access beyond job need, transferred employees retaining prior-role access.
- **Overdue access reviews** — EHR last reviewed 15/03/2025 (overdue), Payment System 10/02/2025 (pending), Cloud Infrastructure 12/01/2025 (overdue), Patient Database never reviewed; HMS review incomplete.
- **Outdated, incomplete policies** — information security policy last reviewed in 2023 with unclear responsibilities and incomplete MFA/monitoring requirements; GDPR policy partially documented or incomplete across Articles 5, 6, 9, 24, 25, 32, and 33.
- **Unresolved assessment findings** — the 2025–2026 GDPR assessment rated user access, privileged access, revocation, monitoring, and management oversight Non-Compliant, with no sufficient evidence of corrective action.

## The policy I wrote

An 18-section GDPR-Based Access Management Policy covering purpose and scope (HMS, EHR, patient databases, HR/payroll, finance/billing, email, cloud, network — employees, clinicians, contractors, third parties), and:

- **GDPR mapping** — Article 5 (confidentiality, integrity, data minimisation), Article 6 (lawful basis), Article 9 (special-category health data), Article 24 (controller responsibility/accountability), Article 25 (data protection by design and by default), Article 32 (security of processing).
- **Access request & approval** — formal request form with business justification and duration; documented reporting-manager **and** system-owner approval before IT provisions anything; no self-approval.
- **Role-based access control (RBAC)** — least privilege, need-to-know, segregation of duties, default deny; role examples (Doctor, Nurse, Receptionist, Billing, HR, IT Administrator) so staff never get unrestricted patient-record access.
- **Privileged access management (PAM)** — separate Privileged Access Register, documented approval, MFA for privileged accounts, no shared admin accounts where avoidable, activity monitoring, **quarterly** privileged reviews, no routine email/browsing from admin accounts.
- **Joiner–Mover–Leaver (JML)** — HR-triggered provisioning, role-change permission removal before new access, and leaver revocation across remote access, email, applications, and privileged permissions at the effective termination time (immediately coordinated with HR for involuntary/high-risk departures).
- **Periodic access reviews** — quarterly for standard, privileged, third-party, and high-risk patient-system access; temporary access reviewed at expiry; outcomes documented with reviewer, date, gaps, and corrective actions.
- **Authentication & enforcement** — unique accounts, strong passwords, MFA for privileged/risk-appropriate access, session locking/timeout, lockout, restricted remote access, authentication logging.
- **Monitoring & escalation** — failed logins, unusual locations/times, out-of-role patient-record access, privilege escalation, disabled-account attempts, unusual downloads; escalation to IT Security/Compliance and DPO breach assessment.
- **Evidence & registers** — access request forms, user/privileged registers, JML tracker, review sheets, modification/revocation log, exception register, monitoring log, GDPR checklist, corrective-action tracker — each with owner, retention, and evidence references.
- **Exceptions & emergency access** — documented justification, approval, expiry, added monitoring; break-glass emergency access logged, justified, and reviewed after use.
- **Roles & responsibilities** — HR, reporting managers, system owners, IT, IT Security, Compliance Officer, DPO, employees, senior management.
- **Non-compliance, review & implementation** — violation reporting/investigation, at-least-annual policy review with version control, and a corrective-action plan assigning each evidence finding (missing approvals, excessive permissions, former-employee accounts, privileged reviews, JML, monitoring, documentation) to a responsible team. The policy states it becomes effective only after formal management approval.

## ServiceNow record

The policy was entered as a ServiceNow GRC policy record: **"GDPR-Based Access Management Policy 1.2"**, Type: Policy, State: **Draft**, Owning group: **Compliance Managers**, Owner: **CISO**, Parent: **NIST CSF v2.0 – Data Security**, Approval method: Select approvers, Valid from 2027-01-04 to 2032-01-04, compliance score 0% (draft, not yet assessed/published). The lifecycle shown is Draft → Review → Awaiting approval → Published → Retired; the record sits at Draft.

**Screenshot note (important):** ServiceNow developer-instance (PDI) holiday maintenance prevented me from capturing my own instance, so the screenshot in `screenshots/` is of my **instructor's ServiceNow page** showing the policy record — it is **not** my personal PDI, and the policy is **not published or approved**. I will replace it with my own instance capture when PDI provisioning resumes.

![ServiceNow policy record — instructor's instance, Draft state](screenshots/servicenow-policy-record-instructor-instance.jpg)

## Tools & skills

**Tools/frameworks:** ServiceNow GRC (Policy and Compliance Management), UK GDPR / Data Protection Act 2018 (Articles 5, 6, 9, 24, 25, 32), NIST CSF v2.0 (Data Security parent record).
**Skills:** document/evidence review, access-management gap analysis, policy writing, RBAC and least-privilege design, privileged access & MFA requirements, JML lifecycle design, access recertification planning, GDPR control mapping, corrective-action planning, audit-ready evidence/register design.

## Source files

Case tabs reviewed: `Case_to_work_on.txt`, `Document_review.txt`, `Evidence.txt`, `Handover_report.txt`, `Policy.txt` (plus class notes `Compliance_cycle.txt`, `GDPR_revisions.txt`).
