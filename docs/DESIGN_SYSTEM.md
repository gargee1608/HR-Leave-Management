# Design System — HR & Leave Management System

Implementation target: **Tailwind CSS + ShadCN UI (Radix)** in Next.js. Tokens below map 1:1 to CSS variables and Tailwind theme extensions.

---

## 1. Principles

1. **Operational clarity over decoration** — managers decide under time pressure; density is OK if scannable.
2. **One primary action per view** — PageHeader CTA is the job-to-be-done.
3. **Status is language + color** — never color alone.
4. **Forms explain consequences** — leave apply always shows balance-after and working days.
5. **Admin = tables; Employee mobile = cards** — same data, different presentation.

Avoid: purple-on-white default AI look, cream+terracotta cliché, broadsheet dense rules, emoji as UI, excessive pills/glow.

---

## 2. Brand & color tokens

```css
:root {
  /* Brand — deep teal/ink (enterprise trustworthy; not purple) */
  --brand-50: #e8f4f3;
  --brand-100: #c5e3e0;
  --brand-500: #0f766e;
  --brand-600: #0d9488;
  --brand-700: #0f5f59;
  --brand-900: #134e4a;

  --canvas: #f4f6f8;
  --surface: #ffffff;
  --surface-elevated: #ffffff;
  --border: #e2e8f0;
  --border-strong: #cbd5e1;

  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-muted: #94a3b8;
  --text-inverse: #ffffff;

  --success: #15803d;
  --success-bg: #dcfce7;
  --warning: #b45309;
  --warning-bg: #ffedd5;
  --danger: #b91c1c;
  --danger-bg: #fee2e2;
  --info: #1d4ed8;
  --info-bg: #dbeafe;

  --focus-ring: #0d9488;
}
```

Leave type colors: configurable per type; provide a curated palette of 8 distinguishable hues with AA contrast on white.

---

## 3. Typography

| Role | Spec |
|------|------|
| Font UI | `Geist Sans` or `IBM Plex Sans` (load via `next/font`) |
| Font mono | `Geist Mono` / `IBM Plex Mono` for IDs, ledger |
| H1 page | 24/32 semibold |
| H2 section | 18/28 semibold |
| Body | 14/20 regular |
| Helper | 12/16 secondary |
| Tabular | `font-variant-numeric: tabular-nums` on balances |

Do not use Inter/Roboto/Arial as the intentional brand face unless forced by existing corporate standards.

---

## 4. Spacing, radius, elevation

- Space scale: 4, 8, 12, 16, 24, 32, 48
- Control height: 36px default, 40px comfortable, 32px compact tables
- Radius: `md` 6–8px controls; `lg` 10–12px panels
- Elevation: prefer 1px border; shadow only for popovers/dropdowns (`shadow-md`)

---

## 5. Layout shell

```
┌──────────┬────────────────────────────────────────┐
│ Sidebar  │ Topbar (search · quick apply · bell · me)│
│ 240→72   ├────────────────────────────────────────┤
│          │ PageHeader (title · crumbs · actions)  │
│          │ Content (max-w-7xl / max-w-[1440px])   │
└──────────┴────────────────────────────────────────┘
```

- Auth routes: no shell; `AuthShell` with brand-forward first viewport
- Content padding: 24 desktop / 16 mobile
- Sticky page action bars for long forms (Apply Leave, Policy Builder)

---

## 6. Component inventory (ShadCN map)

| Product component | Build from |
|-------------------|------------|
| Button / IconButton | `button` |
| TextField, PasswordField | `input` + label |
| Select / Combobox | `select` / `command` |
| DateRangePicker | `calendar` + popover |
| Textarea | `textarea` |
| Checkbox / Switch | `checkbox` / `switch` |
| StatusPill | `badge` variants |
| Avatar / AvatarGroup | `avatar` |
| Dialog / Sheet / Drawer | `dialog` / `sheet` |
| Dropdown | `dropdown-menu` |
| Tabs | `tabs` |
| Toast | `sonner` |
| DataTable | TanStack Table + shadcn table |
| FilterBar | composed inputs |
| EmptyState | custom |
| Skeleton | `skeleton` |
| Stepper | custom
| Timeline | custom
| FileDropzone | custom + input file |
| BalanceCard / StatCard | custom cards |
| LeaveCalendar / ResourceCalendar | custom (FullCalendar optional) |
| ConfirmDialog | `alert-dialog` |
| PageHeader | custom |
| FormSection | fieldset + legend |
| AuthShell | custom layout |
| OTPInput | custom / input-otp |
| ConflictCallout | `alert` |

### StatusPill mapping

| Status | Variant |
|--------|---------|
| DRAFT | secondary |
| PENDING | warning |
| APPROVED | success |
| REJECTED | danger |
| CANCELLED / WITHDRAWN | outline |
| ESCALATED | info |

---

## 7. Pattern recipes

### 7.1 PageHeader
Title + optional description + breadcrumbs + primary Button + secondary actions + optional `FilterBar` below.

### 7.2 DataTable page
PageHeader → FilterBar → Table → Pagination. EmptyState replaces table body.

### 7.3 Form page
PageHeader → FormSections → sticky footer `Cancel` / `Save`. Top error summary for a11y.

### 7.4 Decision page (Approval)
Sticky header with Approve/Reject; scrollable context; required comment on reject.

### 7.5 Wizard
Horizontal Stepper desktop; vertical mobile; prevent skip ahead if invalid.

---

## 8. Motion

Use sparingly (respect `prefers-reduced-motion`):

1. Sidebar collapse width transition 200ms
2. Toast enter/exit
3. Sheet/Dialog fade+scale subtle
4. Balance number change: optional brief highlight (not continuous animation)

---

## 9. Accessibility checklist (WCAG 2.2 AA)

- [ ] Contrast ≥ 4.5:1 body text; 3:1 UI components
- [ ] Visible `:focus-visible` ring using `--focus-ring`
- [ ] Skip to main content link
- [ ] All icon buttons have `aria-label`
- [ ] Form errors: `aria-invalid` + `aria-describedby`
- [ ] Modals: focus trap, Esc, return focus
- [ ] Date picker fully keyboard operable
- [ ] Charts ship data table alternative
- [ ] Touch targets ≥ 44×44 on mobile primary actions
- [ ] Live regions for toasts and async preview on Apply Leave

---

## 10. Responsive breakpoints

| Token | Width | Behavior |
|-------|-------|----------|
| sm | 640 | Single column forms |
| md | 768 | Filter wrap; tables start |
| lg | 1024 | Sidebar visible; 2-col apply form |
| xl | 1280 | Comfortable admin density |
| 2xl | 1536 | Max content width stop |

Mobile priorities: Apply Leave, My Requests, Approvals Inbox, Notification Center, My Profile.

---

## 11. Content & microcopy

- Buttons: verb-first (“Apply leave”, “Approve”, “Post adjustment”)
- Errors: say how to fix (“End date must be on or after start date”)
- Empty: one line + CTA (“No pending approvals. You’re all caught up.”)
- Destructive: exact consequence (“This cancels 3 approved days and restores 3 to Annual Leave.”)

Tone: professional, plain language, no slang, no emoji in product chrome.
