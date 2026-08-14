# HR & Leave Management System — Product Specification

**Version:** 1.0  
**Status:** Implementation-ready  
**Stack target:** Next.js (App Router) · React · TypeScript · Tailwind CSS · ShadCN UI / Radix · PostgreSQL  
**Audience:** Engineering, Product, Design, QA

Related artifact: interactive architecture map in Cursor canvas `hrms-product-architecture.canvas.tsx`.

---

## 1. Product vision

A multi-tenant enterprise SaaS that lets organizations manage **people master data** and a **policy-driven leave lifecycle** (accrual → request → multi-step approval → ledger impact → reporting → audit) with role-appropriate experiences for Employees, Managers, HR Admins, and System Admins.

### 1.1 Business outcomes

| Outcome | Measure |
|---------|---------|
| Reduce leave request cycle time | Median hours from submit → decision |
| Improve coverage predictability | % of approved leave with prior team conflict warning acknowledged |
| Policy compliance | % requests auto-validated vs manual HR correction |
| Audit readiness | 100% leave mutations attributable + exportable |
| Employee self-service | % leave actions completed without HR ticket |

### 1.2 Non-goals (v1)

- Full payroll / payslip generation (export leave liability only)
- Time-clock attendance punch system (optional read-only integration later)
- ATS / recruiting
- Performance management

---

## 2. Personas & roles

| Role | Primary job-to-be-done | Data scope |
|------|------------------------|------------|
| **Employee** | Know balance, request time off, track status | `self` |
| **Manager** | Decide requests without breaking coverage | `team` (direct + optional dotted) |
| **HR Admin** | Configure policy, fix exceptions, report | `company` (HR resources) |
| **System Admin** | Tenant security, RBAC, integrations, audit | `company` (platform) |

**Secondary / future:** Finance (encashment), Location Admin, Auditor (read-only).

Users may hold **multiple roles**. Effective permissions = union of role capabilities, constrained by **data scope** and **field-level** rules (e.g. managers never see compensation).

### 2.1 Capability catalog (canonical)

```
employee:read | employee:create | employee:update | employee:import
leave_balance:read_self | leave_balance:read_team | leave_balance:adjust
leave_request:create | leave_request:read | leave_request:cancel | leave_request:approve | leave_request:reject
leave_policy:* | leave_type:* | holiday:* | blackout:*
workflow:* | delegation:manage
report:team | report:company | report:export
settings:company | settings:roles | settings:integrations | audit:read
notification:read | notification:prefer
```

---

## 3. Domain model (implementation-critical)

### 3.1 Entities

| Entity | Notes |
|--------|-------|
| `Tenant` | Company account, timezone, fiscal year, branding |
| `User` | Auth identity, MFA, status |
| `Employee` | Employment profile linked 1:1 to User (or invite-pending) |
| `Department` / `Designation` / `Location` | Org structure |
| `LeaveType` | Annual, Sick, Unpaid, Maternity, Comp-off, etc. |
| `LeavePolicy` | Accrual rules, eligibility, carry-forward, caps |
| `PolicyAssignment` | Policy → employee/dept/designation with effective dates |
| `LeaveLedgerEntry` | Immutable credit/debit with reason + refs |
| `LeaveRequest` | Header: type, dates, day-parts, reason, status |
| `LeaveRequestDay` | Per-calendar-day breakdown (full/AM/PM/hours) |
| `ApprovalStep` | Ordered steps, assignee, decision, SLA |
| `Holiday` / `BlackoutPeriod` | Calendar constraints |
| `Delegation` | Temporary approval authority |
| `Notification` / `AuditEvent` | Fan-out + compliance |

### 3.2 Leave statuses

`DRAFT` → `PENDING` → `APPROVED` | `REJECTED` | `CANCELLED` | `WITHDRAWN`  
Partial cancel / amend creates linked child request or amendment record.

### 3.3 Balance rule

**Source of truth = ledger.** Displayed balance = sum(credits) − sum(debits) − sum(pending_reservations). Pending requests optionally **reserve** balance to prevent double-spend.

---

## 4. Application architecture

```
┌─────────────────────────────────────────────────────────┐
│  Next.js App Router (React Server Components + Client)  │
│  ShadCN · Tailwind · React Hook Form · Zod · TanStack Q │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTPS / JSON (REST or tRPC)
┌──────────────────────────▼──────────────────────────────┐
│  API: Auth middleware · RBAC · Leave Service · Org Svc   │
│  Jobs: accrual cron · reminders · year-end · exports    │
└──────────────────────────┬──────────────────────────────┘
                           │
     ┌─────────────┬───────┴────────┬────────────┐
     ▼             ▼                ▼            ▼
 PostgreSQL    Object store      Email/SMS    IdP (OIDC)
 (Prisma)      (attachments)     provider     SSO / MFA
```

### 4.1 Frontend conventions

- **App shell:** `AppSidebar` + `Topbar` + `PageHeader` + `Content`
- **Route groups:** `(auth)`, `(app)`, `(admin)`
- **Data:** TanStack Query keys scoped by tenant + resource; optimistic updates only for mark-read / UI prefs
- **Forms:** RHF + Zod; server actions or mutation hooks returning field errors
- **Tables:** server-driven sort/filter/page; URL search params as source of truth

### 4.2 Shared layout regions

| Region | Desktop | Mobile |
|--------|---------|--------|
| Sidebar | 240px collapsible to icon rail | Drawer |
| Topbar | Search, quick apply, bell, avatar | Hamburger, bell, avatar |
| Content | max-width 1280–1440, 24px pad | 16px pad, stacked |
| Page header | Title, crumbs, primary CTA, filters | Title + sticky CTA |

---

## 5. Design system (summary)

Full tokens in `docs/DESIGN_SYSTEM.md`.

- **Typography:** Geist / IBM Plex Sans (UI); tabular lining figures for balances
- **Color:** semantic tokens only (`--brand`, `--success`, `--warning`, `--danger`, `--info`, neutrals)
- **Spacing:** 4/8/12/16/24/32/48
- **Radius:** 6–8px controls; avoid pill overuse
- **Elevation:** 1 subtle border + optional soft shadow on floating menus only
- **Components (reuse):** Button, Input, Select, DateRangePicker, Textarea, Checkbox, Switch, Badge/StatusPill, Avatar, Tabs, Dialog, Sheet, Dropdown, Toast, EmptyState, Skeleton, DataTable, FilterBar, StatCard, Timeline, Calendar, Stepper, FileDropzone, ConfirmDialog, PageHeader, FormSection

**Status colors:** Pending=warning, Approved=success, Rejected=danger, Cancelled=neutral, Draft=info

---

## 6. Global UX states & patterns

Every data screen implements:

| State | Pattern |
|-------|---------|
| Loading | Skeleton matching layout (not generic spinner-only) |
| Empty | Illustration-free empty: headline + 1 sentence + primary CTA |
| Error | Inline alert + retry; 403 dedicated; 404 not-found |
| Success | Toast + optional inline confirmation; destructive requires dialog |
| Partial | Section-level error boundaries |

**Accessibility (all screens):** skip link, focus visible, `aria-invalid` + `aria-describedby`, live regions for toasts, keyboard operable date picker & dialogs, 44px touch targets mobile, respect `prefers-reduced-motion`.

---

## 7. Navigation IA

**Employee:** Home · Leave (Balance, Apply, My requests, Calendar) · People (Directory limited, Org chart) · Notifications · Me  
**Manager:** + Approvals · Team calendar · Team balances · Delegation  
**HR:** + People (full) · Organization · Policies · Adjustments · Reports · Settings (subset)  
**Admin:** + Roles · Integrations · Audit · System

---

# 8. Screen specifications

Conventions for every screen below:

- **API** paths are logical; implement as REST or tRPC procedures with same shape.
- **RBAC** lists minimum role; higher roles inherit unless noted.
- IDs: Auth `A*`, Dashboard `D*`, Employees `E*`, Org `O*`, Leave emp `L*`, Manager `M*`, Policy `P*`, Workflow `W*`, Reports `R*`, Notify `N*`, Settings `S*`.

---

## 8.1 Authentication

### A1 — Login
**Route:** `/login` · **Auth:** public

| Section | Spec |
|---------|------|
| **Purpose** | Authenticate user and establish session. |
| **User goals** | Sign in quickly; recover account; use SSO if configured. |
| **Features** | Email/username + password; Show/hide password; Remember device (optional); SSO buttons (Google/Microsoft/OIDC); Link to forgot password; Tenant discovery if multi-tenant subdomain not used. |
| **UI layout** | Split or centered card (max 420px): logo/product name hero-level on auth surface; form; legal footer links. Ambient branded background (subtle pattern/gradient per design system — not purple-default). |
| **Components** | `AuthShell`, `TextField`, `PasswordField`, `Button`, `Divider`, `SSOButton`, `InlineAlert`, `Link`. |
| **User actions** | Submit credentials; Continue with SSO; Navigate forgot password. |
| **Validations** | Required email format; password required min length client-side; rate-limit messaging; account locked state. |
| **States** | Loading: disable form + button spinner. Error: invalid credentials (generic message). Success: redirect to intended URL or role dashboard. MFA required → A4. Must change password → A5. |
| **API/Data** | `POST /auth/login` → `{ access, refresh?, mfaRequired, mustChangePassword }`. Optional `GET /auth/sso/:provider`. |
| **RBAC** | Public. |
| **Responsive** | Single column; full-width controls ≥44px. |
| **A11y** | Autocomplete attributes; error announced; focus first invalid field. |
| **Dev notes** | Never reveal whether email exists. CSRF for cookie sessions. Store post-login redirect safely (same-origin paths only). |

### A2 — Forgot Password
**Route:** `/forgot-password`

| Section | Spec |
|---------|------|
| **Purpose** | Start password reset without account enumeration. |
| **User goals** | Receive reset instructions. |
| **Features** | Email field; Submit; Success confirmation (always same copy). |
| **UI layout** | Auth card with back to login. |
| **Components** | `AuthShell`, `TextField`, `Button`, `InlineAlert`. |
| **Actions** | Submit email; Back to login. |
| **Validations** | Email format. |
| **States** | Loading; Success (generic); Network error. |
| **API** | `POST /auth/forgot-password` { email } → 202 always. |
| **RBAC** | Public. |
| **Responsive** | Same as login. |
| **A11y** | Clear instructions; success as `role="status"`. |
| **Dev notes** | Token hashed at rest; 15–60 min expiry; single-use. |

### A3 — Reset Password
**Route:** `/reset-password?token=`

| Section | Spec |
|---------|------|
| **Purpose** | Set new password with valid token. |
| **User goals** | Regain access with a strong password. |
| **Features** | New + confirm password; strength meter; invalid/expired token state with request-new-link CTA. |
| **UI layout** | Auth card. |
| **Components** | `PasswordField`, `PasswordStrength`, `Button`. |
| **Actions** | Submit; Request new link. |
| **Validations** | Policy: min 10–12, upper/lower/number/symbol (tenant-configurable); passwords match. |
| **States** | Token invalid; Loading; Success → login. |
| **API** | `POST /auth/reset-password` { token, password }. `GET /auth/reset-password/:token` validate. |
| **RBAC** | Public (token-gated). |
| **Responsive** | Standard auth. |
| **A11y** | Strength text alternative to color alone. |
| **Dev notes** | Invalidate sessions on success. |

### A4 — MFA Verification
**Route:** `/mfa`

| Section | Spec |
|---------|------|
| **Purpose** | Second factor after primary auth. |
| **User goals** | Complete login with TOTP/email/SMS OTP. |
| **Features** | 6-digit OTP input; Resend cooldown; Backup codes; Trust this device (optional). |
| **UI layout** | Auth card; method selector if multiple. |
| **Components** | `OTPInput`, `Button`, `Countdown`. |
| **Actions** | Verify; Resend; Use backup code. |
| **Validations** | Numeric length; attempt limits. |
| **States** | Loading; Invalid code; Locked; Success → app. |
| **API** | `POST /auth/mfa/verify`; `POST /auth/mfa/resend`. |
| **RBAC** | Pre-session MFA challenge. |
| **Responsive** | Large OTP boxes for touch. |
| **A11y** | `inputmode="numeric"`; autocomplete one-time-code. |
| **Dev notes** | Bind challenge to login attempt id. |

### A5 — Force Password Change
**Route:** `/force-password`

| Section | Spec |
|---------|------|
| **Purpose** | Require password update (temp password / policy expiry). |
| **User goals** | Set permanent password to continue. |
| **Features** | Current (if known) + new + confirm; cannot dismiss. |
| **UI layout** | Full-page blocking within AuthShell. |
| **Components** | Password fields, policy checklist. |
| **Actions** | Submit only. |
| **Validations** | Not equal to temporary; meets policy. |
| **States** | Loading; Error; Success → dashboard. |
| **API** | `POST /auth/password/change` { current?, next }. |
| **RBAC** | Authenticated, restricted session. |
| **Responsive** | Standard. |
| **A11y** | Checklist with aria. |
| **Dev notes** | Block all app routes via middleware until cleared. |

### A6 — Session Expired
**Route:** `/session-expired`

| Section | Spec |
|---------|------|
| **Purpose** | Explain logout reason and recover. |
| **User goals** | Re-authenticate without losing context. |
| **Features** | Message; Sign in again (preserves return URL). |
| **UI layout** | Simple auth card. |
| **Components** | `EmptyState`-like message, Button. |
| **Actions** | Go to login. |
| **Validations** | N/A. |
| **States** | Static + deep link. |
| **API** | None. |
| **RBAC** | Public. |
| **Responsive** | Standard. |
| **A11y** | Clear heading hierarchy. |
| **Dev notes** | Triggered by 401 interceptor. |

### A7 — First-Login Onboarding
**Route:** `/onboarding`

| Section | Spec |
|---------|------|
| **Purpose** | Complete profile essentials and acknowledge policies. |
| **User goals** | Finish setup and reach dashboard. |
| **Features** | Steps: verify contact · emergency contact · upload photo (optional) · accept leave/code-of-conduct · tour tips. |
| **UI layout** | Stepper + form panel. |
| **Components** | `Stepper`, `FormSection`, `FileDropzone`, `Checkbox`. |
| **Actions** | Next/Back; Skip optional; Finish. |
| **Validations** | Required fields per step; accept policies required. |
| **States** | Loading profile; Save errors; Success. |
| **API** | `GET /me/onboarding`; `PATCH /me`; `POST /me/onboarding/complete`. |
| **RBAC** | Authenticated incomplete onboarding. |
| **Responsive** | Vertical stepper on mobile. |
| **A11y** | Step announcements. |
| **Dev notes** | Flag `onboardingCompletedAt` on employee. |

---

## 8.2 Dashboards

### D1 — Employee Home
**Route:** `/dashboard` · **Roles:** Employee (+ others if default landing)

| Section | Spec |
|---------|------|
| **Purpose** | At-a-glance leave health and next actions. |
| **User goals** | See balances, pending requests, upcoming time off, quick apply. |
| **Features** | Balance chips by leave type; Pending request list; Upcoming approved leave; Holiday strip (next 30d); Quick Apply CTA; Announcements. |
| **UI layout** | PageHeader “Good morning, {Name}”; 12-col grid: balances (8) + quick actions (4); then two columns requests | calendar peek. |
| **Components** | `StatCard`, `BalanceChip`, `RequestListItem`, `MiniCalendar`, `AnnouncementBanner`, `Button`. |
| **Actions** | Apply leave; Open request; Open calendar; Dismiss announcement. |
| **Validations** | N/A display. |
| **States** | Skeleton cards; Empty “No pending requests”; Error banner with retry. |
| **API** | `GET /dashboard/employee` → balances, pending, upcoming, holidays, announcements. |
| **RBAC** | `leave_balance:read_self`, `leave_request:read`. |
| **Responsive** | Stack sections; sticky Apply FAB optional. |
| **A11y** | Stats labeled; lists keyboard navigable. |
| **Dev notes** | Single aggregated endpoint to avoid waterfall. |

### D2 — Manager Home
**Route:** `/dashboard/manager`

| Section | Spec |
|---------|------|
| **Purpose** | Operate approvals and team coverage. |
| **User goals** | Clear queue; see who’s out; spot risks. |
| **Features** | Pending approval count; SLA-breaching items; Team out today/this week; Coverage conflict alerts; Shortcuts to inbox & team calendar. |
| **UI layout** | KPI row; Approvals table (top 5); Team availability panel; Alerts. |
| **Components** | `StatCard`, `DataTable`, `AvatarGroup`, `Alert`, `Button`. |
| **Actions** | Open approval; Bulk select → approve (if allowed); View team calendar. |
| **Validations** | Bulk approve confirms. |
| **States** | Empty inbox success state; Loading; Error. |
| **API** | `GET /dashboard/manager`. |
| **RBAC** | Manager + `leave_request:approve`. |
| **Responsive** | KPI scroll row; tables → cards. |
| **A11y** | Urgent items announced. |
| **Dev notes** | Sort SLA ascending. |

### D3 — HR Operations Home
**Route:** `/dashboard/hr`

| Section | Spec |
|---------|------|
| **Purpose** | Monitor policy exceptions and workforce leave health. |
| **User goals** | Act on stuck approvals, negative balances, missing policies. |
| **Features** | KPIs: open requests, avg cycle time, employees w/o policy, adjustments MTD; Exception queues; Utilization sparkline. |
| **UI layout** | KPI row; Exceptions tabs; Charts; Quick links to policies/reports. |
| **Components** | `StatCard`, `Tabs`, `DataTable`, `LineChart`, `Callout`. |
| **Actions** | Drill to queues; Assign policy; Open adjustment. |
| **Validations** | N/A. |
| **States** | Loading; Empty healthy state; Error. |
| **API** | `GET /dashboard/hr`. |
| **RBAC** | HR Admin. |
| **Responsive** | Charts full width stack. |
| **A11y** | Chart data table alternative. |
| **Dev notes** | Cache 1–5 min; stream exceptions if large. |

### D4 — System Admin Home
**Route:** `/dashboard/admin`

| Section | Spec |
|---------|------|
| **Purpose** | Platform health and governance. |
| **User goals** | See job failures, SSO status, storage, audit anomalies. |
| **Features** | Job status; Integration health; Recent admin actions; License/seat usage. |
| **UI layout** | Health cards; Failure list; Activity feed. |
| **Components** | `StatCard`, `StatusPill`, `FeedItem`. |
| **Actions** | Retry job; Open integrations; Open audit. |
| **Validations** | Confirm retry. |
| **States** | Degraded banner if jobs failing. |
| **API** | `GET /dashboard/admin`. |
| **RBAC** | System Admin. |
| **Responsive** | Stack. |
| **A11y** | Status not color-only. |
| **Dev notes** | Gate behind admin middleware. |

---

## 8.3 People & profiles

### E1 — Employee Directory
**Route:** `/employees`

| Section | Spec |
|---------|------|
| **Purpose** | Search and browse employees. |
| **User goals** | Find people; open profiles; (HR) create/import. |
| **Features** | Search; Filters: dept, location, status, manager; Sort; Pagination; Column chooser; Export (HR). |
| **UI layout** | PageHeader + FilterBar + DataTable. |
| **Components** | `DataTable`, `FilterBar`, `Avatar`, `StatusPill`, `Button`. |
| **Actions** | Open row; Create; Import; Export. |
| **Validations** | Export size limits. |
| **States** | Loading skeleton rows; Empty “No employees match”; Error. |
| **API** | `GET /employees?query&dept&page&sort`. |
| **RBAC** | Manager: team/dept scope; HR: company. Employees may get limited directory if enabled. |
| **Responsive** | Card list mobile. |
| **A11y** | Table headers + row click keyboard. |
| **Dev notes** | URL-synced filters. |

### E2 — Employee Profile
**Route:** `/employees/:id`

| Section | Spec |
|---------|------|
| **Purpose** | View employment + leave context for one person. |
| **User goals** | Understand role/manager; (HR/Mgr) see leave summary. |
| **Features** | Header identity; Tabs: Overview, Job, Leave, Documents (perm), Timeline/Audit (HR). Leave tab: balances + recent requests. |
| **UI layout** | Profile header; Tabs; Content. |
| **Components** | `Avatar`, `Tabs`, `DescriptionList`, `BalanceChip`, `DataTable`. |
| **Actions** | Edit (HR); Adjust balance (HR); View request. |
| **Validations** | 404/403 pages. |
| **States** | Loading; Forbidden; Not found. |
| **API** | `GET /employees/:id`; `GET /employees/:id/leave-summary`. |
| **RBAC** | Self always; Manager team; HR all. Field masking. |
| **Responsive** | Tabs → select on small screens. |
| **A11y** | Tablist pattern. |
| **Dev notes** | Soft-hide terminated with banner. |

### E3 — Create Employee
**Route:** `/employees/new`

| Section | Spec |
|---------|------|
| **Purpose** | Provision employee + optional invite. |
| **User goals** | Add accurate master data and assign leave policy. |
| **Features** | Sections: Personal, Job, Compensation (optional), Leave policy assignment, Access (invite email/role). |
| **UI layout** | Multi-section form + sticky save bar. |
| **Components** | `FormSection`, inputs, `Select`, `DatePicker`, `Switch` invite. |
| **Actions** | Save; Save & invite; Cancel. |
| **Validations** | Unique employee code/email; join date; manager exists; required job fields. |
| **States** | Submitting; Field errors; Success toast → profile. |
| **API** | `POST /employees`. |
| **RBAC** | HR Admin, System Admin. |
| **Responsive** | Single column. |
| **A11y** | Grouped legends; error summary at top. |
| **Dev notes** | Transaction: employee + policy assignment + user invite. |

### E4 — Edit Employee
**Route:** `/employees/:id/edit`

| Section | Spec |
|---------|------|
| **Purpose** | Update master data with audit. |
| **User goals** | Correct job/org fields; change manager. |
| **Features** | Same sections as create; Effective-dated job changes (optional P1); Danger zone: terminate / reactivate. |
| **UI layout** | Form + side audit peek. |
| **Components** | Form + `ConfirmDialog` for terminate. |
| **Actions** | Save; Terminate. |
| **Validations** | Same as create; block terminate with pending leave unless confirmed. |
| **States** | Loading hydrate; Conflict 409; Success. |
| **API** | `PATCH /employees/:id`; `POST /employees/:id/terminate`. |
| **RBAC** | HR+. |
| **Responsive** | Stack. |
| **A11y** | Confirm dialog focus trap. |
| **Dev notes** | Optimistic locking version field. |

### E5 — Bulk Import
**Route:** `/employees/import`

| Section | Spec |
|---------|------|
| **Purpose** | CSV/XLSX onboard at scale. |
| **User goals** | Upload, map, validate, commit. |
| **Features** | Template download; Upload; Column mapping; Validation report; Commit; Error CSV download. |
| **UI layout** | Stepper wizard. |
| **Components** | `Stepper`, `FileDropzone`, `DataTable` errors, `Button`. |
| **Actions** | Download template; Upload; Map; Validate; Import. |
| **Validations** | Schema + referential (dept codes); max rows. |
| **States** | Parsing; Validation failed; Importing progress; Done summary. |
| **API** | `POST /employees/import/validate`; `POST /employees/import/commit`. |
| **RBAC** | HR+. |
| **Responsive** | Desktop preferred; warn on mobile. |
| **A11y** | Progress `aria-live`. |
| **Dev notes** | Async job for large files; poll status. |

### E6 — My Profile
**Route:** `/me`

| Section | Spec |
|---------|------|
| **Purpose** | Self-service personal data & security. |
| **User goals** | Update contacts; change password; MFA; notification prefs link. |
| **Features** | Editable: phone, address, emergency; Read-only: emp id, dept, manager; Security tab. |
| **UI layout** | Tabs Personal | Security | Preferences. |
| **Components** | Forms, `Switch` MFA. |
| **Actions** | Save; Change password; Enable MFA. |
| **Validations** | Phone formats; password rules. |
| **States** | Saving; Success toast. |
| **API** | `GET/PATCH /me`; security endpoints. |
| **RBAC** | Authenticated self. |
| **Responsive** | Stack. |
| **A11y** | Standard forms. |
| **Dev notes** | HR-locked fields disabled with tooltip. |

### E7 — Org Chart
**Route:** `/org-chart`

| Section | Spec |
|---------|------|
| **Purpose** | Visualize reporting hierarchy. |
| **User goals** | Find reporting lines; navigate to profiles. |
| **Features** | Pan/zoom tree; Search focal employee; Expand/collapse; Export PNG (P2). |
| **UI layout** | Full-bleed canvas under header filters. |
| **Components** | `OrgChartCanvas`, search combobox. |
| **Actions** | Focus node; Open profile. |
| **Validations** | N/A. |
| **States** | Loading tree; Empty orphan warning; Error. |
| **API** | `GET /org/tree?rootId`. |
| **RBAC** | All authenticated (scoped depth optional). |
| **Responsive** | Horizontal scroll; mobile list fallback. |
| **A11y** | Provide list/outline alternative. |
| **Dev notes** | Virtualize large orgs. |

### E8 — Employee Documents
**Route:** `/employees/:id/documents`

| Section | Spec |
|---------|------|
| **Purpose** | Store employment docs & leave attachments archive. |
| **User goals** | Upload/download permitted files. |
| **Features** | List; Upload; Classify type; Delete (policy); Virus scan status. |
| **UI layout** | Table + upload. |
| **Components** | `FileDropzone`, `DataTable`. |
| **Actions** | Upload; Download; Delete. |
| **Validations** | MIME/size; role permissions. |
| **States** | Uploading; Empty; Scan failed. |
| **API** | `GET/POST/DELETE /employees/:id/documents`. |
| **RBAC** | Self limited; HR full. |
| **Responsive** | Stack. |
| **A11y** | File input labeled. |
| **Dev notes** | Signed URLs; never public buckets. |

---

## 8.4 Organization

### O1 — Departments
**Route:** `/org/departments`

| Section | Spec |
|---------|------|
| **Purpose** | Manage department list. |
| **Features** | CRUD table; parent dept; headcount; active flag. |
| **UI** | DataTable + Create dialog/page. |
| **Actions** | Create, edit, archive. |
| **Validations** | Unique code; no cyclic parent. |
| **States** | Empty CTA; Loading; Error. |
| **API** | `GET/POST /departments`. |
| **RBAC** | HR+. |
| **Components** | `DataTable`, `Dialog`/`Form`. |
| **Responsive** | Card list. |
| **A11y** | Standard. |
| **Dev notes** | Soft-delete if employees assigned. |
| **User goals** | Structure company units. |

### O2 — Department Detail
**Route:** `/org/departments/:id`

| Section | Spec |
|---------|------|
| **Purpose** | View dept metadata, head, members. |
| **Features** | Edit form; Members table; Default leave policy override (optional). |
| **UI** | Header + tabs Settings | Members. |
| **Actions** | Save; Add member via employee edit preferred. |
| **API** | `GET/PATCH /departments/:id`. |
| **RBAC** | HR+. |
| **States** | Loading; 404. |
| **Validations** | Head must be employee. |
| **Components** | Form, Table. |
| **Responsive** | Stack. |
| **A11y** | Tabs. |
| **User goals** | Maintain dept accurately. |
| **Dev notes** | Show nested children. |

### O3 — Designations
**Route:** `/org/designations`

| Section | Spec |
|---------|------|
| **Purpose** | Job titles catalog. |
| **Features** | List CRUD; level/band optional; map to policies. |
| **API** | `/designations`. |
| **RBAC** | HR+. |
| **UI** | Table. |
| **States** | Empty/Loading/Error. |
| **Validations** | Unique name/code. |
| **Actions** | Create/Edit/Archive. |
| **Components** | DataTable, Dialog. |
| **Responsive** | Standard. |
| **A11y** | Standard. |
| **User goals** | Normalize titles. |
| **Dev notes** | Used in eligibility rules. |

### O4 — Locations
**Route:** `/org/locations`

| Section | Spec |
|---------|------|
| **Purpose** | Offices/regions for holidays & timezone. |
| **Features** | Address, timezone, region code; assign holiday calendar. |
| **API** | `/locations`. |
| **RBAC** | HR+. |
| **UI** | Table + editor. |
| **User goals** | Location-aware leave calendars. |
| **Actions** | CRUD. |
| **Validations** | Valid TZ IANA. |
| **States** | Standard. |
| **Components** | Form, Select TZ. |
| **Responsive** | Standard. |
| **A11y** | Standard. |
| **Dev notes** | Critical for holiday application. |

### O5 — Reporting Lines
**Route:** `/org/hierarchy`

| Section | Spec |
|---------|------|
| **Purpose** | Bulk fix manager assignments. |
| **Features** | Matrix editor / CSV update; orphan detection; cycle detection. |
| **API** | `GET /org/hierarchy/issues`; `PATCH /employees/managers` bulk. |
| **RBAC** | HR+. |
| **UI** | Issues list + editor. |
| **User goals** | Ensure approval routing works. |
| **Actions** | Assign manager; Export issues. |
| **Validations** | No cycles; manager active. |
| **States** | Healthy empty; Issues found. |
| **Components** | Table, Combobox. |
| **Responsive** | Desktop preferred. |
| **A11y** | Error summaries. |
| **Dev notes** | Run validation job nightly. |

---

## 8.5 Leave — Employee

### L1 — Leave Balance
**Route:** `/leave/balance`

| Section | Spec |
|---------|------|
| **Purpose** | Show entitlements and availability by type. |
| **User goals** | Know what can be taken; understand pending reservations. |
| **Features** | Cards per type: entitled, accrued, used, pending, available; Accrual next date; Carry-forward expiry; Ledger drawer. |
| **UI layout** | Grid of balance cards; policy footnotes; link Apply. |
| **Components** | `BalanceCard`, `Drawer` ledger, `Button`. |
| **Actions** | Apply for type; View ledger; View policy info. |
| **Validations** | N/A. |
| **States** | Loading skeletons; Empty “No leave policy assigned” → contact HR CTA; Error. |
| **API** | `GET /leave/balances`; `GET /leave/balances/:typeId/ledger`. |
| **RBAC** | Self (managers/HR can view via profile). |
| **Responsive** | 1-col cards. |
| **A11y** | Numbers with text labels; available emphasized. |
| **Dev notes** | Show as-of timestamp; explain pending holds. |

### L2 — Apply Leave
**Route:** `/leave/apply`

| Section | Spec |
|---------|------|
| **Purpose** | Create leave request with live validation. |
| **User goals** | Submit correct request first time. |
| **Features** | Leave type select; Date range; Day part (full/AM/PM/hours); Working days preview; Holiday exclusion; Balance impact preview; Team conflict warning; Reason; Attachment (sick etc.); Optional CC; Submit / Save draft. |
| **UI layout** | Two-column: form (7) + live summary sidebar (5); mobile summary collapsible. |
| **Components** | `Select`, `DateRangePicker`, `DayPartToggle`, `Textarea`, `FileDropzone`, `ConflictCallout`, `SummaryPanel`, `Button`. |
| **Actions** | Preview; Submit; Save draft; Cancel. |
| **Validations** | Type required; end ≥ start; positive working days; sufficient balance (or allow negative if policy); blackout block/warn; overlap with existing; attachment required rules; min/max duration; gender/tenure eligibility. |
| **States** | Calculating preview spinner; Field errors; Soft-warn conflicts (acknowledge checkbox); Success → detail; Server 422 map to fields. |
| **API** | `POST /leave/requests/preview`; `POST /leave/requests`. |
| **RBAC** | `leave_request:create` self. |
| **Responsive** | Stack; sticky submit. |
| **A11y** | Live summary `aria-live="polite"`; errors linked. |
| **Dev notes** | Debounce preview; idempotency key on submit. |

### L3 — My Leave Requests
**Route:** `/leave/requests`

| Section | Spec |
|---------|------|
| **Purpose** | History and in-flight requests. |
| **User goals** | Track status; open detail; filter history. |
| **Features** | Tabs/filters by status; Date range; Search; Sort; Row actions. |
| **UI** | FilterBar + DataTable. |
| **Components** | Table, `StatusPill`, filters. |
| **Actions** | Open; Cancel shortcut; Apply new. |
| **Validations** | N/A. |
| **States** | Empty CTA Apply; Loading; Error. |
| **API** | `GET /leave/requests?mine=1&status&from&to`. |
| **RBAC** | Self. |
| **Responsive** | Cards. |
| **A11y** | Status text. |
| **Dev notes** | Default sort updated_at desc. |

### L4 — Leave Request Detail
**Route:** `/leave/requests/:id`

| Section | Spec |
|---------|------|
| **Purpose** | Full request record + timeline. |
| **User goals** | Understand decision path; act (cancel). |
| **Features** | Summary header; Day breakdown; Attachments; Approval timeline; Comments; Balance impact; Audit. |
| **UI** | Header status; 2-col main + timeline. |
| **Components** | `Timeline`, `FileList`, `CommentThread`, `StatusPill`, `Button`. |
| **Actions** | Cancel/Withdraw; Add comment; Download attachment; (Approver) decide via M2. |
| **Validations** | Cancel only if policy allows & status in cancellable set. |
| **States** | Loading; 404; 403; Success toasts. |
| **API** | `GET /leave/requests/:id`; `POST .../comments`. |
| **RBAC** | Participants + HR. |
| **Responsive** | Timeline below. |
| **A11y** | Timeline ordered list. |
| **Dev notes** | Poll while pending if websocket absent. |

### L5 — Cancel / Amend Leave
**Route:** `/leave/requests/:id/cancel` (or modal on L4)

| Section | Spec |
|---------|------|
| **Purpose** | Withdraw pending or cancel approved (full/partial). |
| **User goals** | Free balance / correct plans. |
| **Features** | Full vs partial date selection; Reason; Re-approval if policy requires for approved cancel. |
| **UI** | Dialog or dedicated form. |
| **Components** | `ConfirmDialog`, date picks, textarea. |
| **Actions** | Confirm cancel; Submit amendment. |
| **Validations** | Partial within original range; reason if required. |
| **States** | Submitting; Error; Success. |
| **API** | `POST /leave/requests/:id/cancel`; `POST /leave/requests/:id/amend`. |
| **RBAC** | Owner; HR override. |
| **Responsive** | Full-screen sheet mobile. |
| **A11y** | Focus trap. |
| **Dev notes** | Ledger reversal entries, not deletes. |

### L6 — Company / Team Leave Calendar
**Route:** `/leave/calendar`

| Section | Spec |
|---------|------|
| **Purpose** | Month view of leave & holidays. |
| **User goals** | Pick low-conflict dates; see holidays. |
| **Features** | Month/week toggle; Filters dept/team; Color by type; Privacy: show “Out” without reason to peers if configured; Legend; Click day → apply prefilled. |
| **UI** | Calendar full width + filter sidebar. |
| **Components** | `LeaveCalendar`, filters, legend. |
| **Actions** | Navigate months; Filter; Click event → detail; Apply. |
| **Validations** | Scope enforced server-side. |
| **States** | Loading overlay; Empty month; Error. |
| **API** | `GET /leave/calendar?from&to&scope`. |
| **RBAC** | Employee limited; Manager team; HR company. |
| **Responsive** | Agenda list mobile. |
| **A11y** | Keyboard day grid; agenda alternative. |
| **Dev notes** | Cache by month key. |

### L7 — Comp-Off Request
**Route:** `/leave/comp-off`

| Section | Spec |
|---------|------|
| **Purpose** | Request credit for worked holiday/weekend. |
| **User goals** | Get compensatory balance. |
| **Features** | Worked date; Hours; Evidence; Approver; Expiry policy note. |
| **UI** | Form + summary. |
| **Components** | Form controls, FileDropzone. |
| **Actions** | Submit. |
| **Validations** | Date not future beyond policy; evidence rules. |
| **States** | Standard form states. |
| **API** | `POST /leave/comp-off-requests`. |
| **RBAC** | Employee/Manager if type enabled. |
| **Responsive** | Stack. |
| **A11y** | Standard. |
| **Dev notes** | On approve → ledger credit. |

### L8 — Leave Planner
**Route:** `/leave/planner`

| Section | Spec |
|---------|------|
| **Purpose** | What-if planning without submitting. |
| **User goals** | Explore date ranges vs conflicts/balance. |
| **Features** | Multi scenario; Conflict heatmap; Save scenario local/P2. |
| **UI** | Calendar + scenario panel. |
| **API** | `POST /leave/requests/preview` reuse. |
| **RBAC** | Employee+. |
| **Priority** | P2. |
| **Components** | Calendar, chips. |
| **Actions** | Convert scenario → Apply. |
| **Validations** | Same as preview. |
| **States** | Idle/calculating. |
| **Responsive** | Stack. |
| **A11y** | Non-color conflict cues. |
| **User goals** | Plan confidently. |
| **Dev notes** | No server persistence MVP. |

---

## 8.6 Leave — Manager

### M1 — Approvals Inbox
**Route:** `/approvals`

| Section | Spec |
|---------|------|
| **Purpose** | Queue of items needing decision. |
| **User goals** | Clear backlog efficiently. |
| **Features** | Filters SLA/type/employee; Bulk approve/reject with comment; Sort by SLA; Delegation badge. |
| **UI** | Table + bulk action bar. |
| **Components** | `DataTable`, `Checkbox`, `BulkBar`, `StatusPill`. |
| **Actions** | Open; Bulk approve/reject; Refresh. |
| **Validations** | Bulk reject requires comment. |
| **States** | Empty success; Loading; Error; Partial bulk failure report. |
| **API** | `GET /approvals`; `POST /approvals/bulk`. |
| **RBAC** | Approvers + delegates. |
| **Responsive** | Card with swipe actions optional. |
| **A11y** | Bulk bar announced. |
| **Dev notes** | Optimistic lock per item. |

### M2 — Approval Decision
**Route:** `/approvals/:id`

| Section | Spec |
|---------|------|
| **Purpose** | Decide one request with context. |
| **User goals** | Approve/reject informed by coverage. |
| **Features** | Request summary; Balance; Overlap teammates; History of employee leave; Comment; Approve/Reject; Request info (optional). |
| **UI** | Decision header sticky; Context panels. |
| **Components** | `ConflictPanel`, `Timeline`, `Textarea`, Buttons. |
| **Actions** | Approve; Reject; Request changes. |
| **Validations** | Reject comment required; optional acknowledge conflicts. |
| **States** | Already decided banner; Loading; Success → next inbox item. |
| **API** | `GET /approvals/:id`; `POST /approvals/:id/decide`. |
| **RBAC** | Assigned approver / HR override. |
| **Responsive** | Stack panels. |
| **A11y** | Primary actions labeled clearly. |
| **Dev notes** | On approve finalize ledger debit + notify. |

### M3 — Team Leave Calendar
**Route:** `/team/calendar`

| Section | Spec |
|---------|------|
| **Purpose** | Coverage view for direct reports. |
| **User goals** | Spot overlapping PTO. |
| **Features** | Resource timeline (rows=people); Density alerts; Filter leave types. |
| **UI** | Gantt-style calendar. |
| **Components** | `ResourceCalendar`. |
| **Actions** | Open request; Filter. |
| **API** | `GET /team/calendar`. |
| **RBAC** | Manager+. |
| **States** | Loading; Empty team. |
| **Validations** | Scope. |
| **Responsive** | Horizontal scroll + list. |
| **A11y** | List alternative. |
| **User goals** | Plan staffing. |
| **Dev notes** | Virtualize rows. |

### M4 — Team Leave Balances
**Route:** `/team/balances`

| Section | Spec |
|---------|------|
| **Purpose** | See reports’ available balances. |
| **Features** | Matrix employee × type; Export. |
| **API** | `GET /team/balances`. |
| **RBAC** | Manager+. |
| **UI** | DataTable. |
| **Actions** | Open profile leave tab. |
| **States** | Standard. |
| **Validations** | N/A. |
| **Components** | Table. |
| **Responsive** | Horizontal scroll. |
| **A11y** | Row headers. |
| **User goals** | Coach usage / plan. |
| **Dev notes** | Hide types not assigned. |

### M5 — Delegation
**Route:** `/approvals/delegation`

| Section | Spec |
|---------|------|
| **Purpose** | Delegate approval authority for OOO. |
| **User goals** | Ensure requests don’t stall. |
| **Features** | Delegatee select; Date range; Scope (all/team); Active list; Revoke. |
| **UI** | Form + active delegations table. |
| **Components** | Form, Table, Confirm. |
| **Actions** | Create; Revoke. |
| **Validations** | Overlap warnings; delegatee not self; active employee. |
| **States** | Standard. |
| **API** | `GET/POST/DELETE /delegations`. |
| **RBAC** | Manager+. |
| **Responsive** | Stack. |
| **A11y** | Standard. |
| **Dev notes** | Inbox includes delegated items with badge. |

---

## 8.7 Leave — Policy Admin

### P1 — Leave Types
**Route:** `/admin/leave-types`

| Section | Spec |
|---------|------|
| **Purpose** | Catalog of leave categories. |
| **Features** | List; Active/inactive; Color; Paid flag; Requires attachment. |
| **API** | `/leave-types`. |
| **RBAC** | HR+. |
| **UI** | DataTable + Create. |
| **Actions** | Create/Edit/Archive. |
| **Validations** | Unique code; in-use archive blocked. |
| **States** | Empty CTA. |
| **Components** | Table, Dialog. |
| **Responsive** | Standard. |
| **A11y** | Color + name. |
| **User goals** | Define taxonomy. |
| **Dev notes** | Seed defaults per locale. |

### P2 — Leave Type Editor
**Route:** `/admin/leave-types/:id`

| Section | Spec |
|---------|------|
| **Purpose** | Configure type behavior flags. |
| **Features** | Name, code, color; Unit day/hour; Gender eligibility; Attachment rules; Visibility; Count weekends/holidays flags. |
| **API** | `GET/PUT /leave-types/:id`. |
| **RBAC** | HR+. |
| **UI** | Form sections. |
| **Actions** | Save. |
| **Validations** | Zod schema. |
| **States** | Hydrate/save. |
| **Components** | Form, Switch, ColorPicker. |
| **Responsive** | Stack. |
| **A11y** | Fieldsets. |
| **User goals** | Precise type rules. |
| **Dev notes** | Immutable code after first use. |

### P3 — Leave Policies
**Route:** `/admin/policies`

| Section | Spec |
|---------|------|
| **Purpose** | List policy packages. |
| **Features** | Version; Effective dates; Assigned count; Clone. |
| **API** | `/leave-policies`. |
| **RBAC** | HR+. |
| **UI** | Table. |
| **Actions** | Create, open builder, clone. |
| **States** | Empty. |
| **Validations** | N/A list. |
| **Components** | Table. |
| **Responsive** | Standard. |
| **A11y** | Standard. |
| **User goals** | Manage policy portfolio. |
| **Dev notes** | Version, don’t edit historical silently. |

### P4 — Policy Builder
**Route:** `/admin/policies/:id`

| Section | Spec |
|---------|------|
| **Purpose** | Define accrual & rules for included types. |
| **User goals** | Encode company leave policy accurately. |
| **Features** | Per-type: entitlement, accrual cadence (monthly/annual), prorate join, carry-forward cap/expiry, waiting period, max consecutive, negative balance, sandwich rules; Assignment rules (all/dept/designation); Simulate employee. |
| **UI** | Left type list; Right rule editor; Simulator drawer. |
| **Components** | `RuleForm`, `Simulator`, Tabs. |
| **Actions** | Save draft; Publish version; Simulate; Assign. |
| **Validations** | Caps ≥ 0; dates; at least one type. |
| **States** | Dirty guard; Publish confirm; Errors. |
| **API** | `PUT /leave-policies/:id`; `POST .../publish`; `POST .../simulate`. |
| **RBAC** | HR+. |
| **Responsive** | Desktop preferred. |
| **A11y** | Complex form error summary. |
| **Dev notes** | Publishing creates immutable version; assignments point to version. |

### P5 — Holiday Calendar
**Route:** `/admin/holidays`

| Section | Spec |
|---------|------|
| **Purpose** | Manage public holidays by location/year. |
| **Features** | Year selector; Location tabs; List; Import ICS/CSV; Clone year. |
| **API** | `/holidays?year&locationId`. |
| **RBAC** | HR+. |
| **UI** | Calendar + table dual view. |
| **Actions** | Add; Import; Delete. |
| **Validations** | Unique date/location. |
| **States** | Empty year CTA. |
| **Components** | Calendar, Table, Upload. |
| **Responsive** | Table primary mobile. |
| **A11y** | Dual views. |
| **User goals** | Correct working-day calc. |
| **Dev notes** | Invalidate leave previews on change. |

### P6 — Holiday Editor
**Route:** `/admin/holidays/:id` or modal

| Section | Spec |
|---------|------|
| **Purpose** | Create/edit single holiday. |
| **Features** | Name; Date; Locations multi; Optional/recurring. |
| **API** | `POST/PATCH /holidays`. |
| **RBAC** | HR+. |
| **UI** | Dialog/form. |
| **Actions** | Save. |
| **Validations** | Required fields. |
| **States** | Standard. |
| **Components** | Form, MultiSelect. |
| **Responsive** | Sheet. |
| **A11y** | Standard. |
| **User goals** | Accurate holiday entry. |
| **Dev notes** | Audit changes. |

### P7 — Balance Adjustments
**Route:** `/admin/adjustments`

| Section | Spec |
|---------|------|
| **Purpose** | Manual ledger credits/debits. |
| **User goals** | Fix migrations, goodwill, corrections. |
| **Features** | Employee + type + amount + reason + effective date; Preview new balance; Bulk CSV; Approval dual-control optional. |
| **UI** | Form + recent adjustments table. |
| **Components** | Combobox employee, number, textarea, Table. |
| **Actions** | Post adjustment; Export. |
| **Validations** | Reason min length; amount ≠ 0; employee has type. |
| **States** | Success with ledger id; Error. |
| **API** | `POST /leave/adjustments`; `GET /leave/adjustments`. |
| **RBAC** | HR+ (`leave_balance:adjust`). |
| **Responsive** | Stack. |
| **A11y** | Confirm dialog for large amounts. |
| **Dev notes** | Immutable ledger; never silent edit. |

### P8 — Blackout Periods
**Route:** `/admin/blackouts`

| Section | Spec |
|---------|------|
| **Purpose** | Block or warn leave in critical windows. |
| **Features** | Range; Scope dept/company; Hard block vs warn; Message. |
| **API** | `/blackout-periods`. |
| **RBAC** | HR+. |
| **UI** | Table + form. |
| **Actions** | CRUD. |
| **Validations** | End ≥ start. |
| **States** | Standard. |
| **Components** | Form, Table. |
| **Responsive** | Standard. |
| **A11y** | Standard. |
| **User goals** | Protect business peaks. |
| **Dev notes** | Enforced in preview/submit. |

### P9 — Year-End Processing
**Route:** `/admin/year-end`

| Section | Spec |
|---------|------|
| **Purpose** | Run carry-forward & lapse jobs. |
| **User goals** | Close year safely. |
| **Features** | Dry-run report; Exceptions; Commit job; Rollback window P2. |
| **UI** | Wizard: select year → dry-run → review → commit. |
| **Components** | Stepper, Table, Progress. |
| **Actions** | Dry-run; Commit; Download report. |
| **Validations** | Confirm typed year. |
| **States** | Job running; Failed partial; Complete. |
| **API** | `POST /leave/year-end/dry-run`; `POST /leave/year-end/commit`; job status. |
| **RBAC** | HR+ / Admin. |
| **Responsive** | Desktop. |
| **A11y** | Progress live region. |
| **Dev notes** | Idempotent job; lock year. |

### P10 — Encashment Queue
**Route:** `/admin/encashment`

| Section | Spec |
|---------|------|
| **Purpose** | Process leave encashment requests. |
| **Features** | Queue; Approve → export to payroll CSV. |
| **API** | `/encashments`. |
| **RBAC** | HR+. |
| **Priority** | P2. |
| **UI** | Table. |
| **Actions** | Approve/Reject; Export. |
| **Validations** | Policy allows encashment. |
| **States** | Empty. |
| **Components** | Table. |
| **Responsive** | Standard. |
| **A11y** | Standard. |
| **User goals** | Pay unused leave. |
| **Dev notes** | Ledger debit + finance event. |

---

## 8.8 Workflows

### W1 — Workflow Templates
**Route:** `/admin/workflows`

| Section | Spec |
|---------|------|
| **Purpose** | List approval flows. |
| **Features** | Default per leave type; Active versions. |
| **API** | `/workflows`. |
| **RBAC** | HR+/Admin. |
| **UI** | Table. |
| **Actions** | Create/Open. |
| **User goals** | Govern approval paths. |
| **Components** | Table. |
| **Validations** | N/A. |
| **States** | Empty. |
| **Responsive** | Standard. |
| **A11y** | Standard. |
| **Dev notes** | Seed: Manager → HR for long leave. |

### W2 — Workflow Builder
**Route:** `/admin/workflows/:id`

| Section | Spec |
|---------|------|
| **Purpose** | Define ordered steps & conditions. |
| **Features** | Steps: Manager, Department Head, HR, Specific role/user; Conditions on days/type; Parallel optional P2; SLA hours. |
| **UI** | Canvas list builder (not full BPMN). |
| **Components** | Step cards, Select, Switch. |
| **Actions** | Add step; Reorder; Save; Publish. |
| **Validations** | ≥1 step; resolvable assignee. |
| **States** | Dirty guard. |
| **API** | `PUT /workflows/:id`. |
| **RBAC** | HR+/Admin. |
| **Responsive** | Desktop. |
| **A11y** | Reorder keyboard. |
| **User goals** | Match org approval matrix. |
| **Dev notes** | Resolve assignees at request time. |

### W3 — Escalation Rules
**Route:** `/admin/escalations`

| Section | Spec |
|---------|------|
| **Purpose** | Auto-remind / reassign on SLA breach. |
| **Features** | After N hours remind; escalate to manager’s manager / HR. |
| **API** | `/escalation-rules`. |
| **RBAC** | HR+/Admin. |
| **Priority** | P2. |
| **UI** | Rules table. |
| **Actions** | CRUD. |
| **Validations** | Positive hours. |
| **States** | Standard. |
| **Components** | Form, Table. |
| **Responsive** | Standard. |
| **A11y** | Standard. |
| **User goals** | Reduce stuck approvals. |
| **Dev notes** | Driven by scheduled worker. |

---

## 8.9 Reports & analytics

### R1 — Reports Hub
**Route:** `/reports`

| Section | Spec |
|---------|------|
| **Purpose** | Entry to standard reports. |
| **Features** | Cards by category; Recents; Favorites. |
| **API** | `GET /reports/catalog`. |
| **RBAC** | Manager+/HR. |
| **UI** | Card grid (interaction containers OK). |
| **Actions** | Open report. |
| **User goals** | Find analytics fast. |
| **Components** | ReportCard. |
| **States** | Loading. |
| **Validations** | N/A. |
| **Responsive** | 1–3 cols. |
| **A11y** | Card as link. |
| **Dev notes** | Permission-filter catalog. |

### R2 — Leave Utilization
**Route:** `/reports/utilization`

| Section | Spec |
|---------|------|
| **Purpose** | Usage by dept/type/time. |
| **Features** | Filters; Bar/line charts; Table drilldown; Export. |
| **API** | `GET /reports/utilization`. |
| **RBAC** | Manager scoped; HR company. |
| **UI** | Filters + charts + table. |
| **Actions** | Export CSV/XLSX. |
| **States** | No data; Loading. |
| **Validations** | Date range max span. |
| **Components** | Charts, Table, FilterBar. |
| **Responsive** | Chart stack. |
| **A11y** | Data table alt. |
| **User goals** | Spot over/under use. |
| **Dev notes** | Pre-agg tables for speed. |

### R3 — Balance Report
**Route:** `/reports/balances`

| Section | Spec |
|---------|------|
| **Purpose** | Point-in-time balances all employees. |
| **Features** | As-of date; Filters; Export; Negative balance highlight. |
| **API** | `GET /reports/balances`. |
| **RBAC** | HR+. |
| **UI** | Heavy DataTable. |
| **Actions** | Export. |
| **States** | Standard. |
| **Validations** | As-of ≤ today. |
| **Components** | Table. |
| **Responsive** | Horizontal scroll. |
| **A11y** | Row tones + text. |
| **User goals** | Liability snapshot. |
| **Dev notes** | Async export if >10k rows. |

### R4 — Team Availability
**Route:** `/reports/availability`

| Section | Spec |
|---------|------|
| **Purpose** | % available by day for planning. |
| **Features** | Heatmap; Threshold alerts. |
| **API** | `GET /reports/availability`. |
| **RBAC** | Manager+. |
| **UI** | Heatmap + legend. |
| **Actions** | Adjust filters. |
| **States** | Standard. |
| **Validations** | Range. |
| **Components** | Heatmap. |
| **Responsive** | Scroll. |
| **A11y** | Numeric matrix alt. |
| **User goals** | Staff projects. |
| **Dev notes** | P1. |

### R5 — Compliance Audit Report
**Route:** `/reports/compliance`

| Section | Spec |
|---------|------|
| **Purpose** | Policy violations & overrides. |
| **Features** | Negative balances; HR overrides; Late approvals; Missing attachments. |
| **API** | `GET /reports/compliance`. |
| **RBAC** | HR+/Admin. |
| **UI** | Sections of tables. |
| **Actions** | Export; Drill. |
| **States** | Healthy empty. |
| **Validations** | N/A. |
| **Components** | Tables, Callouts. |
| **Responsive** | Stack. |
| **A11y** | Standard. |
| **User goals** | Audit prep. |
| **Dev notes** | Tie to AuditEvent. |

### R6 — Export Center
**Route:** `/reports/exports`

| Section | Spec |
|---------|------|
| **Purpose** | Track async export jobs. |
| **Features** | Status; Download link expiry; Retry. |
| **API** | `GET /exports`; download signed URL. |
| **RBAC** | Requester + HR. |
| **UI** | Table. |
| **Actions** | Download; Retry. |
| **States** | Processing; Failed; Ready. |
| **Validations** | Auth on download. |
| **Components** | Table, StatusPill. |
| **Responsive** | Standard. |
| **A11y** | Status text. |
| **User goals** | Retrieve large files. |
| **Dev notes** | TTL 24–72h. |

---

## 8.10 Notifications

### N1 — Notification Center
**Route:** `/notifications`

| Section | Spec |
|---------|------|
| **Purpose** | In-app notification inbox. |
| **User goals** | Catch approvals, decisions, reminders. |
| **Features** | Unread filter; Mark read/all; Deep links; Types icons. |
| **UI** | List + detail peek. |
| **Components** | `NotificationList`, filters. |
| **Actions** | Open; Mark read; Mark all. |
| **API** | `GET /notifications`; `POST /notifications/read`. |
| **RBAC** | Self. |
| **States** | Empty; Loading. |
| **Validations** | N/A. |
| **Responsive** | Full list. |
| **A11y** | Unread count on bell; live region. |
| **Dev notes** | Also topbar popover. |

### N2 — Notification Preferences
**Route:** `/notifications/preferences`

| Section | Spec |
|---------|------|
| **Purpose** | Channel opt-in per event. |
| **Features** | Matrix event × in-app/email; Digest vs instant. |
| **API** | `GET/PUT /notification-preferences`. |
| **RBAC** | Self (admin can force mandatory). |
| **UI** | Toggle matrix. |
| **Actions** | Save. |
| **Validations** | Mandatory channels locked. |
| **States** | Saving. |
| **Components** | Switch grid. |
| **Responsive** | Stack rows. |
| **A11y** | Table headers. |
| **User goals** | Reduce noise. |
| **Dev notes** | Defaults sensible. |

### N3 — Email Templates
**Route:** `/admin/email-templates`

| Section | Spec |
|---------|------|
| **Purpose** | Customize transactional email copy. |
| **Features** | Template list; Variables; Preview; Locale. |
| **API** | `/email-templates`. |
| **RBAC** | HR+/Admin. |
| **Priority** | P2. |
| **UI** | Editor + preview pane. |
| **Actions** | Save; Reset default. |
| **Validations** | Required variables present. |
| **States** | Standard. |
| **Components** | Code/Text editor, Preview. |
| **Responsive** | Desktop. |
| **A11y** | Preview iframe title. |
| **User goals** | Brand communications. |
| **Dev notes** | Sandbox HTML carefully. |

---

## 8.11 Platform settings

### S1 — Company Settings
**Route:** `/settings/company`

| Section | Spec |
|---------|------|
| **Purpose** | Tenant profile & leave global defaults. |
| **Features** | Legal name; Logo; Timezone; Week start; Fiscal year; Working days; Branding colors. |
| **API** | `GET/PATCH /tenant`. |
| **RBAC** | HR+/Admin. |
| **UI** | Form sections. |
| **Actions** | Save. |
| **Validations** | IANA TZ; working days ≥1. |
| **States** | Saving. |
| **Components** | Form, Upload logo. |
| **Responsive** | Stack. |
| **A11y** | Standard. |
| **User goals** | Correct global calc basis. |
| **Dev notes** | Affects all date math. |

### S2 — Roles & Permissions
**Route:** `/settings/roles`

| Section | Spec |
|---------|------|
| **Purpose** | Configure RBAC roles. |
| **Features** | Role list; Permission matrix; Clone role; System roles locked. |
| **API** | `/roles`; `/permissions`. |
| **RBAC** | System Admin. |
| **UI** | Split list + matrix. |
| **Actions** | Create; Edit perms; Assign users link. |
| **Validations** | Unique name; cannot remove last admin. |
| **States** | Standard. |
| **Components** | Checkbox matrix. |
| **Responsive** | Desktop. |
| **A11y** | Matrix row/col headers. |
| **User goals** | Least-privilege access. |
| **Dev notes** | Cache permission sets on session. |

### S3 — Users & Access
**Route:** `/settings/users`

| Section | Spec |
|---------|------|
| **Purpose** | Manage login accounts & role binding. |
| **Features** | Invite; Disable; Reset MFA; Force password; Link employee. |
| **API** | `/users`. |
| **RBAC** | Admin; HR invite limited. |
| **UI** | Table + drawers. |
| **Actions** | Invite; Disable; Resend. |
| **Validations** | Email unique. |
| **States** | Standard. |
| **Components** | Table, Dialog. |
| **Responsive** | Standard. |
| **A11y** | Standard. |
| **User goals** | Control access. |
| **Dev notes** | Separate User vs Employee. |

### S4 — Integrations
**Route:** `/settings/integrations`

| Section | Spec |
|---------|------|
| **Purpose** | SSO, Slack, calendar, HRIS connectors. |
| **Features** | Cards per integration; Connect OAuth; Status; Config. |
| **API** | `/integrations`. |
| **RBAC** | System Admin. |
| **UI** | Integration cards (config containers). |
| **Actions** | Connect; Disconnect; Test. |
| **Validations** | Required config fields. |
| **States** | Connected/Error. |
| **Components** | Cards, Forms. |
| **Responsive** | Stack. |
| **A11y** | Status text. |
| **User goals** | Extend platform. |
| **Dev notes** | Secrets in vault; never client echo. |

### S5 — Audit Log
**Route:** `/settings/audit`

| Section | Spec |
|---------|------|
| **Purpose** | Immutable activity trail. |
| **Features** | Filters actor/entity/date/action; Diff JSON; Export. |
| **API** | `GET /audit-events`. |
| **RBAC** | HR scoped; Admin full. |
| **UI** | Dense table + detail drawer. |
| **Actions** | Export; View diff. |
| **Validations** | Date max range. |
| **States** | Empty; Loading. |
| **Components** | Table, Code diff. |
| **Responsive** | Drawer full. |
| **A11y** | Standard. |
| **User goals** | Investigate changes. |
| **Dev notes** | Append-only store; retention policy. |

### S6 — Privacy & Retention
**Route:** `/settings/privacy`

| Section | Spec |
|---------|------|
| **Purpose** | Data retention & export/delete requests. |
| **Features** | Retention days; DSAR export; Anonymize ex-employee. |
| **API** | `/privacy/*`. |
| **RBAC** | System Admin. |
| **Priority** | P2. |
| **UI** | Forms + request queue. |
| **Actions** | Save policy; Run export. |
| **Validations** | Min retention legal. |
| **States** | Jobs. |
| **Components** | Form, Table. |
| **Responsive** | Standard. |
| **A11y** | Standard. |
| **User goals** | Meet compliance. |
| **Dev notes** | Legal hold flag. |

### S7 — Help & Support
**Route:** `/help`

| Section | Spec |
|---------|------|
| **Purpose** | In-app help. |
| **Features** | FAQ; Contact HR; Policy PDFs; Keyboard shortcuts. |
| **API** | `GET /help/articles` optional CMS. |
| **RBAC** | All. |
| **UI** | Search + article list. |
| **Actions** | Open article; Contact. |
| **States** | Empty CMS fallback static. |
| **Validations** | N/A. |
| **Components** | Search, Accordion. |
| **Responsive** | Stack. |
| **A11y** | Landmarks. |
| **User goals** | Self-serve answers. |
| **Dev notes** | Link contextual help from Apply Leave. |

---

## 9. Cross-cutting API contracts (samples)

### Preview leave
```http
POST /api/v1/leave/requests/preview
{ "leaveTypeId": "...", "startDate": "2026-08-10", "endDate": "2026-08-14", "dayPart": "FULL" }

→ {
  "workingDays": 5,
  "holidaysExcluded": 0,
  "balanceAvailable": 12,
  "balanceAfter": 7,
  "conflicts": [{ "employeeId": "...", "dates": ["2026-08-12"] }],
  "blackouts": [],
  "errors": [],
  "warnings": []
}
```

### Decide approval
```http
POST /api/v1/approvals/{id}/decide
{ "decision": "APPROVED" | "REJECTED", "comment": "..." }
```

---

## 10. Delivery phases

| Phase | Scope |
|-------|-------|
| **MVP (P0)** | Auth A1–A4; Dashboards D1–D3; Employees E1–E4,E6; Org O1–O3; Leave L1–L5; Manager M1–M3; Policy P1–P7; Reports R1–R3; Notifications N1; Settings S1,S3,S5 |
| **Phase 2 (P1)** | MFA polish, import, org chart, calendar, delegation, blackouts, year-end, workflows, more reports, SSO |
| **Phase 3 (P2)** | Planner, encashment, escalations, email templates, privacy, documents depth |

---

## 11. QA acceptance themes

- Balance never drifts from ledger reconciliation job
- Overlapping leave blocked per policy
- Approver scope cannot decide outside team/delegation
- Cancel approved leave reverses ledger correctly
- All admin mutations appear in audit log
- WCAG AA spot-check on Apply Leave, Approvals, Policy Builder
- Mobile: Apply Leave + Approvals Inbox usable end-to-end

---

## 12. Open decisions (resolve before build)

1. Day-based vs hour-based primary unit (recommend day + optional hours on types)
2. Soft vs hard conflict on team overlap (recommend warn + acknowledge)
3. Whether pending requests reserve balance (recommend yes)
4. SSO mandatory vs optional per tenant
5. Multi-currency encashment (defer P2)

---

*End of product specification v1.0 — suitable for ticket breakdown into epics: Auth, People, Leave Engine, Approvals, Policy Admin, Reporting, Platform.*
