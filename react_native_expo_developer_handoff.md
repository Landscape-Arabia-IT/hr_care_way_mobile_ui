# HR Care Way (v4) — React Native & Expo Developer Handoff

> **Important Note:** The **179 HTML/Tailwind screens** in this workspace are interactive high-fidelity **visual prototypes** for design review, Figma/ZIP export, and engineering reference. They are **not** production-ready React Native components; implement the production mobile app using the Expo / React Native architecture, tokens, and API integration patterns below.

---

## 1. Production Technical Architecture
- **Framework:** Expo SDK 52+ (React Native 0.76+, New Architecture enabled)
- **Language:** TypeScript (strict mode)
- **Routing:** `expo-router` (typed file-based routes with RBAC permission guards)
- **Styling:** NativeWind v4 (consuming `tailwind.config.js` tokens directly)
- **Server State & Caching:** `TanStack Query` v5 (query keys scoped by `[companyId, branchId, role, locale]`, optimistic updates only on idempotent actions)
- **Client State:** `Zustand` (auth session, active company/branch context, theme `light | dark`, locale `en | ar`, offline queue)
- **Animations & Glass:** `react-native-reanimated` v3 (`damping: 20, stiffness: 240`), `expo-blur` (`BlurView` `intensity={45}` + native iOS Liquid Glass navigation where supported)
- **Icons & Fonts:** `phosphor-react-native` (1.5px stroke, rounded caps), `Inter` (300–700) + `IBM Plex Sans Arabic` (500, 700)
- **Backend:** **Laravel REST API v1 + Laravel Sanctum** (replacing NativePHP while preserving all existing Laravel business logic, policies, and multi-stage approval workflows)

---

## 2. Role-Based Navigation Maps (9 Predefined Roles + Custom Roles)
Navigation is **permission-gated** from the `/api/v1/auth/me` permissions payload (`Zustand` + `expo-router` `<Redirect />` / tab visibility). Employee Self-Service (ESS) remains logically separated from Administrative, PRO, Finance, and Reviewer modules:

| Role | Floating Tab Bar (4 Tabs) | Primary Role Modules |
| :--- | :--- | :--- |
| **Employee** | Home, Requests, Payroll, Profile | ESS Attendance, Leaves, Permissions, Shifts, Payslips, Loans, Docs, AI |
| **HR Manager** | Home, Approvals, Staff, Profile | Employee Admin, ZKTeco/Attendance Admin, Leave Admin, Recruitment, Onboarding/Exit, Investigations |
| **PRO Executive** | Home, PRO Queue, Visas, Licenses | Visa/EID Renewals, Amer/Tasheel/ICP Pipeline, Company Gov Expiries, Exit Visa Cancellation |
| **Accountant** | Home, Payroll, Loans/EOSB, Profile | Payroll Preparation, Loan Schedules, Final Settlements, Expense Verification |
| **Accountant Manager** | Home, Payroll Run, Approvals, Profile | WPS Batch Approval, Loan/Advance Financial Sign-Off, Multi-Stage Approvals |
| **Accounts Reviewer** | Home, Audit Queue, Reports, Profile | Independent Financial Audit Queue (Payroll, Settlements, Loans, PRO Fees) |
| **Administrative** | Home, Assets/Docs, Requests, Profile | Assigned Assets, Certificates/NOCs, Support Tickets, Exit IT/Admin Clearance |
| **Company Admin** | Home, Approvals, Org/Admin, Profile | Multi-Stage CEO/Admin Approval, Company/Branch Settings, Analytics |
| **Super Admin** | Home, Approvals, Admin, Profile | Multi-Company Switcher, Roles & RBAC Matrix, Final Override Authority |
| **Custom Roles** | Dynamic (Home + permitted tabs) | Computed dynamically from Laravel RBAC permission flags |

---

## 3. Navigation Structure (`expo-router`)
```text
app/
├── (auth)/                      # v4-auth-* (Splash, Welcome, Login, Company, Forgot/OTP/Reset, Biometric, UAE PASS Future)
├── (tabs)/                      # Floating Liquid Glass Tab Bar (permission-filtered per role)
│   ├── index.tsx                # Role-aware Dashboard (v4-home-en-light/dark, ar-light/dark, manager)
│   ├── requests.tsx             # v4-ent-my-requests / role queue
│   ├── payroll.tsx              # v4-pay-dashboard / v4-fin-payroll-run
│   └── profile.tsx              # v4-prof-main + Settings
└── (modules)/
    ├── attendance/              # 13 ESS screens + v4-hr-att-admin (ZKTeco)
    ├── leaves-shifts/           # 10 leave + 3 permissions + 4 shifts + v4-hr-leave-admin
    ├── payroll-finance/         # 9 payroll + 7 loans + 4 advances/expenses + v4-fin-payroll-run + v4-fin-reviewer-queue
    ├── docs-certs/              # 4 documents + 6 certificates
    ├── pro-gov/                 # 4 PRO screens (dashboard, visa-list, gov-detail, company expiries)
    ├── exit-investigations/     # 3 exit screens (resignation, clearance, settlement) + 2 investigation screens
    ├── approvals-manager/       # 13 manager/approval screens + v4-mgr-multistage-detail (delegation + override)
    ├── recruitment-enterprise/  # 5 recruitment + 14 enterprise screens + v4-hr-employees
    ├── admin-rbac/              # v4-admin-company + v4-admin-roles
    ├── ai-assistant/            # 6 Care Way AI screens (Gemini Q&A + planned write confirmation)
    └── settings-system/         # 9 settings + 10 system states
```

---

## 4. Existing vs. Planned Feature Classification

| Classification | Modules & Features |
| :--- | :--- |
| **Documented Existing Backend (Laravel API v1 + ZKTeco + Gemini)** | Sanctum Auth, Multi-Company/Branch, ESS Dashboard, ZKTeco Attendance Sync, Leave Requests/Balances, Payroll/Payslips/WPS/EOSB, Loans/Advances, Documents/Certificates, Recruitment, Multi-Stage Approvals, Gemini AI Read Q&A, Company/RBAC |
| **Existing Web Backend — Requires New Mobile API Endpoints** | PRO & Gov Relations (`v4-pro-*`), Resignation & Exit Clearance (`v4-exit-*`), HR Investigations (`v4-inv-*`), Accounts Reviewer Audit Queue (`v4-fin-reviewer-queue`) |
| **Planned / Verify Backend Before Release** | Mobile Face Recognition (`v4-att-face-*`), GPS Geofencing (`v4-att-gps/map`), Live Team Location Tracking (`v4-mgr-live-tracking`), UAE PASS Login & Digital Signatures (`v4-auth-uaepass`, `v4-mgr-uaepass-sign`), AI Write Actions (`v4-ai-confirm`), Task Management (`v4-task-*`), Expense Claims (`v4-fin-expense*`), Shift Exchange (`v4-shift-change`) |

---

## 5. Design Tokens, Liquid Glass & RTL Specifications
- **Tokens (`tailwind.config.js` + `v4-theme.css`):** Primary `#102B49`, Champagne Gold `#C7A76B`, Light Surface `#F5F7FA`, Dark Surface `#0B1220`, Semantic Success `#10B981`, Warning `#F59E0B`, Error `#EF4444`, Info `#0EA5E9`.
- **Liquid Glass:** Apply `BlurView` selectively to floating bottom tab bars, top navigation back/action pills, AI assistant glass surfaces, and modal sheets.
- **Arabic RTL & Formatting:** `i18next` + `I18nManager.forceRTL(lang === 'ar')`, mirror directional Phosphor icons (`caret-left/right`, `arrow-left/right`), format currency with `tabular-nums` + `AED` suffix, and dates as `DD/MM/YYYY`.

---

## 6. Screen Inventory Summary (175 Unique v4 Screens)
- **Sections 01–14 (Foundation & Enterprise):** 158 screens
- **Section 15 (PRO, Exit & Investigations):** 9 screens
- **Section 16 (Finance, HR Admin, Multi-Stage Approvals & RBAC):** 8 screens
- **Coverage Matrix:** See `docs/FEATURE_COVERAGE_MATRIX.md`
