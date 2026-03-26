# VisitMe — Step 1: Full Screen Inventory & UX Audit

**Date:** 2026-03-26
**Source Frontend:** `/home/jefferey/OneDrive/Projects/Visitme/visit-me`
**Source API:** `/home/jefferey/OneDrive/Projects/Visit-me-api`

---

## Tech Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 + TypeScript + Vite 7 |
| UI Library | Radix UI primitives + Tailwind CSS 4 (oklch colors) |
| Icons | Lucide React |
| State | React Context (7 contexts) + React Hook Form + Zod |
| Auth | Azure MSAL (Entra ID) + Custom Kiosk JWT |
| Real-time | SignalR (2 hubs: kiosk + dashboard) |
| Backend | ASP.NET Core 8 / Entity Framework Core 9 / SQL Server |
| Integrations | Gallagher, Twilio, Azure Face API, Microsoft Graph |

---

## Screen Inventory (27 Screens)

### Authenticated Dashboard Screens (21)

| # | Screen | File Path | Description |
|---|--------|-----------|-------------|
| 1 | **Dashboard Home** | `src/app/dashboard/overview.tsx` | Draggable card grid showing visit stats, recent activity, and quick actions |
| 2 | **Dashboard Layout** | `src/app/dashboard/page.tsx` | Sidebar nav + top bar + breadcrumbs wrapper for all authenticated views |
| 3 | **Sites List** | `src/app/dashboard/sites/page.tsx` | Card grid of physical locations with add/edit/delete |
| 4 | **Site Detail** | `src/app/dashboard/sites/site-dashboard.tsx` | Individual site config — hosts, kiosks, prereqs assigned to site |
| 5 | **Employees** | `src/app/dashboard/employees/page.tsx` | Searchable/sortable table of internal staff with column visibility toggles |
| 6 | **Visitors List** | `src/app/dashboard/visitors/page.tsx` | Searchable/sortable table of external visitors |
| 7 | **Visitor Boards** | `src/app/dashboard/visitors/boards/page.tsx` | Kanban drag-and-drop board (e.g., VIP board) for visual visitor tracking |
| 8 | **Kiosks List** | `src/app/dashboard/kiosks/page.tsx` | Table of check-in kiosks with activation status |
| 9 | **Kiosk Detail** | `src/app/dashboard/kiosks/kiosk-dashboard.tsx` | Single kiosk config — branding, identity features, deactivation |
| 10 | **Visits List** | `src/app/dashboard/visits/page.tsx` | All visits with search, filtering, check-in/out status |
| 11 | **Visit Detail** | `src/app/dashboard/visits/visit-details.tsx` | Single visit — visitor info, prereq completion, host, timeline |
| 12 | **Member Detail** | `src/app/dashboard/members/member-details.tsx` | Person profile — visits, identities, roles across companies |
| 13 | **Settings** | `src/app/dashboard/settings/page.tsx` | Tabbed settings: email templates, communications (SMS/email), integrations (Gallagher/Twilio/M365), branding |
| 14 | **Prerequisites List** | `src/app/prereqs/page.tsx` | Manage prereqs (documents, training videos, signatures) |
| 15 | **Prerequisite Detail** | `src/app/prereqs/details.tsx` | Single prereq config and site assignments |
| 16 | **Reports** | `src/app/reports/page.tsx` | Visit analytics and reporting |
| 17 | **Roles** | `src/app/roles/page.tsx` | Role definitions with permission matrix (Owner/Admin/Host/Guest) |
| 18 | **Users** | `src/app/users/page.tsx` | Company user management — invite, assign roles |
| 19 | **Approvals** | `src/app/approvals/page.tsx` | Pending document reviews and visit approvals |
| 20 | **Support/Wiki** | `src/app/support/page.tsx` | Help documentation and training videos |
| 21 | **My Dashboard** | `src/app/my-dashboard/page.tsx` | Personal view — my visits, my identities, identity sharing toggle |
| 22 | **Accept Invitation** | `src/app/accept-invitation/page.tsx` | Invitation acceptance flow (pre-company selection) |

### Public / Kiosk Screens (6)

| # | Screen | File Path | Description |
|---|--------|-----------|-------------|
| 23 | **Kiosk Activate** | `src/app/kiosk/activate.tsx` | 8-character activation code entry for new kiosk devices |
| 24 | **Kiosk Landing** | `src/app/kiosk/landing.tsx` | Touchscreen home — three paths: walk-up, returning visitor, pre-registered check-in |
| 25 | **Public Visit Check-in** | `src/app/public/visit/page.tsx` | Token-based visitor flow: complete prereqs (training, signatures, document upload, QR scan) |
| 26 | **Host Decision** | `src/app/public/visit-host-decision/page.tsx` | Host approves/denies incoming visitor (email link) |
| 27 | **Document Consent** | `src/app/public/document-consent/page.tsx` | Approve/decline documents (token-based) |
| 28 | **Touchless Check-in** | `src/app/public/touchless/page.tsx` | QR-initiated contactless check-in (no kiosk interaction needed) |

### Key Sub-Flows (embedded, not separate routes)

| Flow | Location | Description |
|------|----------|-------------|
| **Onboarding Wizard** | `components/onboarding-page.tsx` | First-time company setup (appears when no company exists) |
| **Walk-Up Registration** | `components/walkup-visitor-form.tsx` | Multi-step kiosk form: identity → host → prereqs → photo → confirm |
| **Returning Visitor Lookup** | `components/returning-visitor-lookup.tsx` | Search by name/email/phone for repeat visitors |
| **Identity Gathering** | `components/identity-gathering-flow.tsx` | Wizard to collect identity credentials (email, phone, biometrics) |
| **Pre-Reg Check-in** | `components/prereg-checkin-flow.tsx` | Streamlined check-in for visitors with existing appointments |

---

## Modal/Dialog Inventory (17 Dialogs)

| # | Dialog | Purpose |
|---|--------|---------|
| 1 | Add Company | Create/edit organization |
| 2 | Add Site | Create/edit physical location |
| 3 | Add Host | Register staff member |
| 4 | Add Visitor | Register external visitor |
| 5 | Add Visit | Schedule a visit |
| 6 | Add Kiosk | Register new kiosk device |
| 7 | Add Prereq | Create prerequisite requirement |
| 8 | Add/Edit Role | Role CRUD with permission toggles |
| 9 | Assign Hosts to Site | Bulk host-site assignment |
| 10 | Edit User Roles | Change user authorization |
| 11 | Invite User | Send company invitation |
| 12 | Company Member | Edit visitor/employee profile |
| 13 | Visitor Details | Full visitor information view |
| 14 | Document Review | Review uploaded documents |
| 15 | Send Alert | Broadcast alert to visitors |
| 16 | Confirmation | Generic delete/action confirmation |
| 17 | Activation Code | Kiosk code entry overlay |

---

## UX Anti-Patterns Found

### Critical

1. **Comic Sans in font stack** — `tailwind.config.js` lists Comic Sans MS as fallback. Inappropriate for enterprise security software.

2. **`window.confirm()` used for destructive actions** — 5+ instances across sites, visits, roles, and company pages. The app already has a `ConfirmationDialog` component that's being bypassed.

3. **Inconsistent error handling** — Some pages use `alert()`, others silently fail, others show raw error messages. No unified error boundary.

### Moderate

4. **No search debounce** — Visitor and employee tables fire API calls on every keystroke.

5. **Loading state inconsistency** — Mix of full-page `GlobalLoadingOverlay`, inline `ContentLoading` spinners, and one `DashboardCardSkeleton`. No skeleton screens for tables or forms.

6. **Breadcrumbs only on dashboard wrapper** — Nested routes like `/members/:id` and `/kiosks/:id` lose navigation context.

7. **Session expiry dialog blocks all interaction** — No countdown timer, no way to dismiss, forces binary choice.

8. **Table sort state not persisted** — Column visibility, sort direction, and search query reset on navigation.

9. **Timezone ambiguity** — `TimezoneHint` component exists but used inconsistently. Users managing multi-timezone sites may not know which time they're looking at.

10. **Identity type displayed as numbers** — My Dashboard shows identity types 0-7 requiring mental mapping instead of labels/icons.

### Minor

11. **No required field indicators** — Forms lack asterisks or bold labels for required fields.

12. **Drag-and-drop dashboard cards have no visual affordance** — No grab cursor, no drag handle, no feedback while dragging.

13. **Toast positioning hardcoded** — `top-20 right-4` assumes fixed top bar height, fragile on mobile.

14. **Dark mode flash possible** — Theme stored in localStorage but no pre-render class initialization on most pages.

15. **No WCAG contrast audit** — oklch color variables with no documented contrast ratios.

---

## Component Count Summary

| Category | Count |
|----------|-------|
| Page/Route screens | 27 |
| Modal/Dialog components | 17 |
| Base UI components (Radix) | 25 |
| Custom components | 52 |
| Context providers | 7 |
| Custom hooks | 10 |
| API client modules | 25+ |
| **Total components** | **~102** |

---

## API Endpoints Summary (34 Controllers)

### Core CRUD
- `/api/company` — Company management
- `/api/company/{id}/sites` — Site management
- `/api/company/{id}/visitors` — Visitor management
- `/api/company/{id}/visits` — Visit management (check-in/out, CRUD)
- `/api/company/{id}/hosts` — Host/staff management
- `/api/company/{id}/kiosks` — Kiosk management

### Auth & Users
- `/api/me` — Current user profile
- `/api/invitations` — Join/invite workflows

### Roles & Permissions
- `/api/company/{id}/roles` — Role definitions
- `/api/company/{id}/members/{id}/roles` — Role assignment

### Prerequisites & Documents
- `/api/company/{id}/prereqs` — Prerequisite setup
- `/api/company/{id}/prereq-assignments` — Link prereqs to visit types
- `/api/company/{id}/visits/{id}/document-prereqs` — Document completion tracking

### Kiosk Operations
- `/api/kiosk/activate` — Activate kiosk with code
- `/api/kiosk/config` — Kiosk configuration
- `/api/kiosk/heartbeat` — Status ping
- `/api/kiosk/hosts` — Available hosts for walk-ups
- `/api/kiosk/background-image` — Kiosk UI background
- `/api/kiosk/public/*` — Check-in workflow

### Public/Visitor Flows (token-protected)
- `/public/visits/{id}` — Public visit details
- `/public/visits/{id}/prereqs/{id}/complete` — Complete prereq
- `/public/visits/{id}/approve` — Approve visit
- `/public/visits/{id}/scan-kiosk-qr` — QR scan
- `/public/visits/{id}/prereqs/{id}/upload` — Document upload
- `/public/document-consent` — Document consent
- `/public/visit-host-decision` — Host approval flow

### Integrations
- `/api/company/{id}/integrations` — Integration setup
- Gallagher, Twilio, Microsoft, Azure, Biometric Facial sub-endpoints

### Communications
- `/api/company/{id}/communications` — Message/alert setup
- `/api/company/{id}/alerts` — Alert management
- `/api/company/{id}/email-templates` — Email templates

### Reports & Other
- `/api/company/{id}/reports` — Analytics
- `/api/touchless` — Touchless check-in
- `/api/support/training-videos` — Training content
- `/api/document-reviews` — Document review workflows
- `/api/health` — Health checks

### SignalR Hubs (Real-time)
- `/hubs/kiosk` — Kiosk notifications
- `/hubs/dashboard` — Dashboard live updates

---

## Data Model Summary (19 Core Entities)

| Entity | Purpose |
|--------|---------|
| Person | Global user identity (linked to Entra ID) |
| Company | Top-level organization |
| Site | Physical location within a company |
| Kiosk | Check-in device |
| KioskIdentityFeature | Biometric features per kiosk |
| Visit | Check-in/out record |
| VisitType | Category of visits |
| Visitor | Visitor entity with history |
| Prereq | Pre-visit requirements |
| Document | Uploaded documents for review |
| PersonIdentity | Verified identity credentials |
| OtpCode | Phone verification codes |
| TouchlessSession | Contactless check-in session |
| CompanyIntegration | External system connections |
| EmailTemplate | Custom email templates per company |
| TrainingVideo | Support training content |
| UserInvitation | Company join invitations |
| VisitHostDecisionRequest | Host approval workflow |
| AccessZoneAssignment | Gallagher access control mapping |

### Junction Tables (9)
CompanyMember, RoleAssignment, SiteAssignment, Role, RolePermission, PrereqAssignment, PrereqCompletion, PrereqReviewerRole, IdentityVisibility
