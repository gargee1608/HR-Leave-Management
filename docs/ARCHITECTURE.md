# Technical Architecture — HR & Leave Management System

Companion to `PRODUCT_SPECIFICATION.md`. This document is the engineering blueprint for a production multi-tenant HR + Leave SaaS.

---

## 1. Recommended stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| App | Next.js 15 App Router + TypeScript | SSR auth gates, RSC for read-heavy admin, single deployable |
| UI | Tailwind + ShadCN/Radix | Accessible primitives, fast enterprise UI |
| Validation | Zod (+ React Hook Form) | Shared client/server schemas |
| Data fetching | TanStack Query | Cache, retries, mutation lifecycle |
| UI state | Zustand (minimal) | Sidebar, table column prefs only |
| API | tRPC *or* REST Route Handlers / NestJS | Prefer NestJS if separate service scale needed |
| ORM | Prisma or Drizzle on PostgreSQL | Strong migrations + relations |
| Auth | Auth.js / Clerk / Microsoft Entra ID | SSO + MFA enterprise-ready |
| Jobs | Inngest or BullMQ + Redis | Accruals, SLA, year-end, exports |
| Files | S3-compatible + signed URLs | Attachments & exports |
| Email | SES/SendGrid + React Email | Transactional |
| Observability | OpenTelemetry + Sentry | Traces + errors |
| Feature flags | GrowthBook / Flagsmith / Unleash | Gradual module rollout |

---

## 2. Repository structure (suggested monorepo)

```
/apps/web                 Next.js UI
/apps/api                 (optional) NestJS API
/packages/db              Prisma schema + client
/packages/leave-engine    Pure domain: preview, accrual math
/packages/rbac            Permission helpers
/packages/ui              ShadCN wrappers / design tokens
/packages/email           Templates
/docs                     Product & design specs
```

Keep **leave math in a pure package** with unit tests — UI and HTTP must not reimplement day-count rules.

---

## 3. Multi-tenancy

- **Row-level:** every business table has `tenant_id`
- **Resolution:** subdomain (`acme.app.com`) or `Host` header + user membership
- **Isolation:** all queries go through `withTenant(ctx)` helper; integration tests attempt cross-tenant reads
- **Storage:** object keys prefixed `tenant/{id}/...`

---

## 4. AuthN / AuthZ flow

```
Browser → Middleware (session) → RSC/layout role gate
       → API handler → requireSession → requirePermission(action, resource)
                     → assertDataScope(entity)
```

### Scope resolver

| Scope | Rule |
|-------|------|
| self | `employee.userId === session.userId` |
| team | employee.managerId chain / delegation |
| department | employee.departmentId ∈ managedDepts |
| company | HR/Admin roles |

Delegations expand team scope temporarily for `leave_request:approve`.

---

## 5. Leave engine

### 5.1 Working days

```
workingDays = each date in [start, end]
  where weekday ∈ tenant.workingDays
  and not holiday(location, date)
  apply dayPart fraction (1 | 0.5 | hours/workdayHours)
```

### 5.2 Preview pipeline (ordered)

1. Load employee, type, policy version, location holidays  
2. Eligibility (tenure, gender, probation)  
3. Compute working days  
4. Blackout hard-fail / soft-warn  
5. Overlap with own requests  
6. Team conflict detect (informational)  
7. Balance available − reserved pending  
8. Return errors[] / warnings[] / impact  

### 5.3 Ledger

```text
LeaveLedgerEntry {
  id, tenantId, employeeId, leaveTypeId,
  amount,              // + credit, - debit
  entryType,           // ACCRUAL | ADJUSTMENT | REQUEST_DEBIT | REQUEST_REVERSAL | CARRY_FORWARD | LAPSE | COMP_OFF
  effectiveOn,
  referenceType, referenceId,
  createdBy, createdAt, note
}
```

**Invariant:** approved request creates debit; cancel creates reversal credit; never mutate past rows.

### 5.4 Accrual job

Monthly/annual cron per policy assignment → idempotent key `(assignmentId, period)` → credit entry.

### 5.5 Year-end

Dry-run computes carry-forward vs lapse → commit writes ledger batch + marks year closed.

---

## 6. Approval runtime

On submit:

1. Resolve workflow template for leave type + duration conditions  
2. Materialize `ApprovalStep[]` with concrete assignee userIds  
3. Status `PENDING` on step 0; notify  
4. On decide: close step → next or finalize  
5. Finalize APPROVED → ledger debit + release reservation semantics  
6. REJECTED → release reservation; no debit  

SLA worker: escalate per rules; notify; optional reassignment.

---

## 7. Data model (core tables)

`tenants`, `users`, `employees`, `departments`, `designations`, `locations`,  
`leave_types`, `leave_policies`, `leave_policy_versions`, `policy_assignments`,  
`leave_ledger_entries`, `leave_requests`, `leave_request_days`, `approval_steps`,  
`holidays`, `blackout_periods`, `delegations`, `notifications`, `audit_events`,  
`attachments`, `export_jobs`

Indexes: `(tenant_id, employee_id, status)` on requests; `(tenant_id, employee_id, leave_type_id)` on ledger; GIN/JSON only if needed for audit diffs.

---

## 8. API surface (modules)

| Module | Examples |
|--------|----------|
| Auth | login, mfa, password, sso callback |
| Me | profile, onboarding, prefs |
| Employees | CRUD, import, documents |
| Org | departments, designations, locations, hierarchy |
| Leave | balances, preview, requests, cancel, calendar |
| Approvals | inbox, decide, bulk, delegation |
| Admin leave | types, policies, holidays, adjustments, year-end |
| Workflows | templates, publish |
| Reports | utilization, balances, exports |
| Settings | tenant, roles, users, integrations, audit |

Version prefix `/api/v1`. Idempotency-Key header on POST create request & adjustments.

---

## 9. Frontend architecture

### Route groups

```
app/(auth)/login/...
app/(app)/dashboard/...
app/(app)/leave/...
app/(app)/approvals/...
app/(admin)/admin/...
app/(admin)/settings/...
```

### Server vs client

- **Server Components:** static shells, permission-gated layouts, initial tables where SEO irrelevant but TTFB helps  
- **Client:** Apply Leave preview, calendars, bulk selection, policy builder simulator  

### Query keys

```ts
['leave','balances', employeeId]
['leave','requests', { status, page }]
['approvals','inbox', filters]
```

---

## 10. Security

- HTTPS only; Secure/HttpOnly/SameSite cookies or short-lived access + rotate refresh  
- RBAC on every mutation; field-level DTOs (strip salary from manager views)  
- Attachment MIME allowlist + size cap + AV scan  
- Rate limit auth & preview endpoints  
- Audit every admin/ledger mutation  
- CSRF for cookie session  
- SSRF-safe webhook URLs for integrations  

---

## 11. Reliability & jobs

| Job | Schedule | Notes |
|-----|----------|-------|
| Accrual | Nightly / month-end | Idempotent |
| SLA escalate | Every 15 min | |
| Reminder pending | Daily | |
| Year-end | Manual trigger | Dry-run first |
| Export builder | On demand | |
| Ledger reconcile | Nightly | Alert on drift |

Use outbox pattern for email/notifications tied to DB transactions.

---

## 12. Testing strategy

| Layer | Focus |
|-------|-------|
| Unit | leave-engine day math, carry-forward, eligibility |
| Integration | API + DB tenant isolation, approve→ledger |
| E2E | Playwright: apply→approve→balance; cancel reversal |
| A11y | axe on Apply, Inbox, Policy Builder |
| Load | preview & calendar month endpoints |

---

## 13. Environments

`local` → `staging` (anon data) → `prod`.  
Migrations expand-contract. Feature flags for P1/P2 modules.

---

## 14. MVP build order (engineering sequence)

1. Tenant + auth + RBAC middleware  
2. Employee + org CRUD  
3. Leave types + policies + assignment  
4. Ledger + balances read API  
5. Preview + submit request  
6. Approval inbox + decide + finalize  
7. Employee/Manager dashboards  
8. Holidays + calendar  
9. Adjustments + audit  
10. Reports + exports  
11. Hardening: import, delegation, year-end, SSO  

This order unblocks vertical slices demoable every 1–2 sprints.
