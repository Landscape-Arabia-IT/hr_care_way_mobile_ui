# HR Care Way — Feature Coverage Matrix (Backend ↔ Mobile)

> **Source of Truth:** HR Care Way Laravel REST API v1 + Sanctum Backend & Functional Guide.  
> **Design Foundation:** 175 v4 iOS 26 Liquid Glass Mobile Prototypes (158 core ESS/Manager/Enterprise screens + 17 role-based PRO, Exit, Investigation, Finance, HR Admin & Multi-Stage Approval screens).

---

## 1. Predefined Roles & Permission Scope

| Role | Primary Mobile Scope |
| :--- | :--- |
| **Super Admin** | Full multi-company, branch, role/permission matrix, system & override authority |
| **Company Admin** | Company/branch settings, HR/Finance oversight, final CEO/Admin approval stage |
| **HR Manager** | Employee management, recruitment, onboarding/offboarding, leave/attendance admin, investigations, HR approval stage |
| **Accountant** | Payroll preparation, loan/advance/expense verification, EOSB & final settlement calculation |
| **Accountant Manager** | Monthly payroll run approval, WPS batch sign-off, loan/expense financial approval |
| **PRO Executive** | UAE Visa/Emirates ID/Labour Card renewals, Tasheel/Amer/ICP tracking, company gov expiries |
| **Administrative** | Office assets, documents, certificates/NOCs, travel/tickets, facility support |
| **Accounts Reviewer** | Independent financial audit queue (payroll, loans, expenses, final settlements) |
| **Employee** | Full Employee Self-Service (ESS): attendance, leaves, payslips, loans, docs, AI assistant, requests |
| **Custom Roles** | Granular permission-gated access driven by Laravel Spatie/RBAC permissions returned on login |

---

## 2. Backend Module Coverage Matrix

| Backend Module | Existing Backend Functionality | Existing Mobile Screens (v4) | New / Missing Screens Added | Applicable Roles | Required Approval Workflow | API Availability Status | Implementation Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Authentication & Multi-Company** | Sanctum login, OTP/reset, company/branch context, biometric unlock | `v4-auth-splash`, `welcome`, `login`, `company`, `forgot`, `otp`, `reset`, `biometric`, `v4-ent-company-switch`, `v4-ent-branch-switch` | — | All Roles | None | Laravel REST API v1 + Sanctum | Designed (v4) |
| **UAE PASS Integration** | Future OAuth login & digital signature | `v4-auth-uaepass`, `v4-mgr-uaepass-sign` | — | All Roles / Approvers | Digital Signature | **Planned / Verify Backend** | Designed (Future) |
| **Home & Notifications** | Role dashboard, announcements, notifications, quick actions | `v4-home-en-light/dark`, `ar-light/dark`, `v4-manager-dashboard`, `v4-home-*` | — | All Roles | None | Laravel REST API v1 + Sanctum | Designed (v4) |
| **Attendance & ZKTeco** | ZKTeco device sync, daily logs, correction & overtime requests | `v4-att-dashboard`, `checkin`, `history`, `detail`, `calendar`, `correction`, `overtime`, `breaks` | `v4-hr-att-admin` (ZKTeco Sync & Override) | Employee, HR Manager, Manager | Manager Rec → HR Approval | Laravel REST API v1 + Sanctum (ZKTeco) | Designed + Admin Added |
| **Mobile Biometric & GPS Attendance** | Face recognition, GPS geofencing, live team tracking | `v4-att-face-scan/success/fail`, `v4-att-gps`, `v4-att-map`, `v4-mgr-live-tracking` | — | Employee, Manager, HR | None / Policy-gated | **Planned / Verify Backend** | Designed (v4) |
| **Leave Management** | Leave balances, requests, team calendar, types, attachments | `v4-leave-dashboard`, `balances`, `list`, `new`, `types`, `dates`, `detail`, `timeline`, `team-cal`, `success` | `v4-hr-leave-admin` (Balance Adjustments) | Employee, Manager, HR Manager | Manager Rec → HR Approval → Admin (if extended) | Laravel REST API v1 + Sanctum | Designed + Admin Added |
| **Permissions & Shifts** | Permission hours, work schedules, weekly shifts | `v4-perm-list/new/detail`, `v4-shift-schedule/weekly/detail` | `v4-shift-change` (Shift Exchange) | Employee, Manager, HR | Manager Rec → HR Approval | Laravel API (Shift Exchange: **Planned**) | Designed (v4) |
| **Payroll, WPS & EOSB** | Monthly payslips, earnings/deductions, WPS info, EOSB calculator | `v4-pay-dashboard`, `overview`, `payslip`, `history`, `earnings`, `deductions`, `preview`, `wps`, `eosb` | `v4-fin-payroll-run` (Payroll Batch Approval) | Employee, Accountant, Accountant Mgr, Accounts Reviewer | Accountant → Accountant Mgr → Accounts Reviewer → Admin | Laravel REST API v1 + Sanctum | Designed + Finance Added |
| **Loans, Advances & Expenses** | Employee loans, installment schedules, early settlement, salary advance | `v4-loan-dashboard`, `list`, `detail`, `new`, `calc`, `schedule`, `settle`, `v4-fin-advance` | `v4-fin-reviewer-queue` (Audit Queue) | Employee, HR, Accountant, Accountant Mgr, Reviewer | Manager → HR → Finance Mgr → Accounts Reviewer | Loans/Advances: Laravel API; Expenses: **Planned / Verify** | Designed + Reviewer Added |
| **Expense Claims** | Expense submission, receipts, reimbursement tracking | `v4-fin-expenses`, `v4-fin-expense-new`, `v4-fin-expense-detail` | — | Employee, Manager, Accountant, Reviewer | Manager → Finance Mgr → Accounts Reviewer | **Planned / Verify Backend** | Designed (v4) |
| **Documents & Certificates** | Employee docs, expiry alerts, salary/employment/NOC letters | `v4-doc-list/detail/upload/expiring`, `v4-cert-list/new/preview/salary/employment/noc` | — | Employee, HR, Administrative, PRO | HR / Administrative Approval | Laravel REST API v1 + Sanctum | Designed (v4) |
| **PRO & Government Relations** | UAE Visa, Emirates ID, Labour Card, Amer/Tasheel/ICP tracking, company trade license | — | `v4-pro-dashboard`, `v4-pro-visa-list`, `v4-pro-gov-detail`, `v4-pro-expiries` | PRO Executive, HR Manager, Company Admin | PRO Execution → HR / Finance Fee Approval | **Requires New Mobile API Endpoints** (existing web backend) | **New Screens Added** |
| **Recruitment & Onboarding** | Job vacancies, candidates, interviews, onboarding checklist | `v4-rec-dashboard`, `vacancies`, `candidates`, `candidate-detail`, `interviews`, `v4-ent-onboarding` | — | HR Manager, Manager, Company Admin | Hiring Mgr → HR → Admin | Laravel REST API v1 + Sanctum / Web Sync | Designed (v4) |
| **Resignation & Employee Exit** | Resignation submission, notice period, clearance checklist, final settlement | `v4-ent-offboarding` | `v4-exit-resignation-new`, `v4-exit-clearance`, `v4-exit-settlement` | Employee, Manager, HR, PRO, Accountant, Reviewer | Manager → HR → IT/Admin/PRO Clearance → Finance → Reviewer | **Requires New Mobile API Endpoints** | **New Screens Added** |
| **Complaints & Investigations** | Grievances, disciplinary records, confidential investigation cases | `v4-ent-disciplinary`, `v4-ent-grievances` | `v4-inv-cases`, `v4-inv-detail` | Employee (submit), HR Manager, Company Admin | HR Investigation Committee → Admin/CEO | **Requires New Mobile API Endpoints** | **New Screens Added** |
| **Tasks, Assets & Performance** | Assigned assets, acknowledgment/return, KPIs, goals, reviews | `v4-asset-*`, `v4-perf-*`, `v4-task-*` | — | Employee, Manager, HR, Administrative | Manager / Administrative Sign-off | Assets/Perf: Laravel API; Tasks: **Planned / Verify** | Designed (v4) |
| **Multi-Stage Approval Engine** | Sequential approvals, delegation, acting-on-behalf, admin override | `v4-mgr-approvals`, `review`, `decision`, `signature`, `v4-mgr-delegation` | `v4-mgr-multistage-detail` | Manager, HR, Admin, Finance Mgr, Reviewer, Super Admin | Sequential 1–5 Stages + Delegation + Override | Laravel REST API v1 + Sanctum | Designed + Engine Added |
| **Company & Role Administration** | Employee admin directory, company/branch config, 9 roles + custom RBAC | `v4-ent-directory`, `v4-ent-org-chart`, `v4-ent-policies` | `v4-hr-employees`, `v4-admin-company`, `v4-admin-roles` | Super Admin, Company Admin, HR Manager | Super Admin / Company Admin | Laravel REST API v1 + Sanctum | **New Screens Added** |
| **Care Way AI Assistant** | Gemini-powered HR Q&A, insights, reports | `v4-ai-welcome`, `chat`, `prompts`, `insights`, `reports` | `v4-ai-confirm` (Write actions) | All Roles (permission-filtered) | Confirmation for write actions | Gemini Q&A: **Documented**; AI Write Actions: **Planned** | Designed (v4) |
