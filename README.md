# IAM User Lifecycle Management and RBAC Simulation

I built an Excel-based IAM simulation for 20 fictional employees. It models RBAC, joiner-mover-leaver events, dual approvals, access reviews and segregation of duties. Formulas compare actual access with role policy and flag risks. The dashboard summarizes findings. It is a learning lab, not a real IAM deployment.

## Quick start
Extract ZIP, open IAM_RBAC_Management.xlsx, enable automatic calculation, and save a practice copy. Read the report and execute the test workbook. No macros or external services.

## Files
- IAM_RBAC_Management.xlsx
- IAM_Project_Report.pdf
- IAM_Test_Cases.xlsx
- IAM_Interview_Questions.pdf
- IAM_Architecture.png
- JML_Workflow.png

## Executive summary
This fictional Excel lab models identity governance for 20 employees, five roles and eight applications. It is not a deployed IAM system.

## Objective and problem
Prevent unnecessary access, stale accounts and conflicting duties. Demonstrate a repeatable approval and review process with evidence.

## Scope and architecture
Employees is the identity source; RBAC is the policy source; Review is the actual entitlement inventory and comparison engine. Requests and JML_Audit record simulated actions; SoD models fine-grained business entitlements. Dashboard summarizes current data.

## RBAC and least privilege
Each department has one baseline role. HR can edit HR data, Finance can edit Finance data, Sales can edit CRM, IT has directory and IT administration rights, Security can monitor security. Email and limited VPN are common. No Access is the default. Directory represents simulated Active Directory only.

## JML workflow
Joiners E001-E003: record HR notice, create identity, assign role, approve, provision and verify. Movers E006-E008: simulate transfer from a previous department, approve, remove old permissions, assign current role and verify. E008 retains Finance access as a deliberate exception. Leavers E018-E020: disable, revoke and verify. E018 is deliberately incomplete. JML_Audit is a sample manual history, not an automatically generated log.

## Access request workflow
Enter justification, select manager and owner decisions. Both must approve; either rejection overrides approval. Pending requests must not be provisioned. Update provisioning and completion date manually; the control check flags provisioning without approval. Requests do not automatically update Review. Confirm policy and identity status before provisioning.

## Access review methodology
Filter Review by Detection and Risk. Actual is editable; Role and Expected are calculated with VLOOKUP and MATCH. Unknown identity is orphaned; terminated active accounts or residual access are flagged; inactive identities with access are flagged; other differences are unauthorized, missing or mismatched. An Administrator mismatch is high risk. Compare actual and expected to distinguish excess from insufficient rights; privilege creep is a retained old entitlement, not a separate automated label. Record reviewer and status only after checking evidence.

## SoD management
Five rules cover vendor/payment, purchase order, self-approval, identity creation/certification and log administration/audit. Each row represents a user and rule. Yes/Yes triggers a High violation. Remove one entitlement and verify independently. The rule catalog is descriptive; entitlement flags are manually maintained, not inferred from application permissions.

## Implementation steps
Open workbook in Excel with automatic calculation enabled. Inspect RBAC, Employees, Requests, Review, SoD, JML_Audit and Dashboard. Work on a copy. Change only input columns, preserve formulas, and record changes in audit. For a mover update department and role, then align actual access. For a leaver update employment/account status, revoke actual permissions and verify. Use filters to inspect exceptions.

## Expected baseline
20 employees, 18 active, 2 disabled, 4 pending, 3 approved, 3 rejected, 23 access finding rows, 5 SoD conflicts, 7 high-risk employee identities and 50% review completion. Findings count rows, not unique accounts; orphan is excluded from employee KPI. These are calculated sample expectations, not manual test results.

## Security best practices
Use unique identities, MFA, separate admin accounts, time-bound privilege, independent approvals, periodic certification, secure audit storage and prompt offboarding. Never store real credentials in this lab.

## Limitations and future enhancements
Excel cannot enforce access, authenticate users, perform real provisioning, or guarantee tamper-proof evidence. Fixed ranges cover the supplied dataset; extend formulas and KPI ranges when adding records. Review status is manual and may become stale after changes. No exception expiry or real approval identity verification. Future work: API connectors, identity reconciliation, immutable logs, automated certification, PAM vault and just-in-time access.

## Conclusion
The lab demonstrates IAM reasoning and control validation, not enterprise product administration. Execute the test workbook and retain screenshots and actual outcomes before claiming testing experience.

## Two-hour walkthrough
- 00-15 min: Open Dashboard and Employees; identify terminated and inactive records.
- 15-35 min: Inspect RBAC and Review; compare E004 Finance and E006 HR; explain least privilege.
- 35-55 min: Change request decisions; observe status and provisioning control; restore original inputs.
- 55-75 min: Walk JML audit; simulate E004 transfer and E018 offboarding on a copy; log changes manually.
- 75-90 min: Filter high-risk findings; remove one SoD entitlement and verify dashboard changes.
- 90-110 min: Execute test cases individually from baseline, record actual values and Pass/Fail; restore inputs between tests.
- 110-120 min: Practise introduction, explain limitations and capture screenshots of your own results.

## Resume bullets
- Designed an Excel-based IAM simulation for 20 fictional identities across five departments and eight applications.
- Modeled RBAC, least privilege, JML lifecycle and dual-approval access request workflows.
- Implemented formula-driven access review, SoD conflict detection, risk classification and KPI reporting.
- Developed manual test cases and remediation procedures for orphaned, inactive and terminated accounts.

## Testing
Manual results intentionally blank. Restore baseline between tests.
