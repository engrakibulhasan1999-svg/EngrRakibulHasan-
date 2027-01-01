# CIVIL ESTIMATE PRO — Phase 1 Architecture

**Status:** Phase 1 approved; no application implementation, migrations, or production rates are included.  
**Repository baseline:** Empty Git repository at the time of this document.

## 1. Architecture decisions

### Proposed system shape

- **Web/PWA:** Next.js App Router, React, TypeScript, Tailwind CSS and shadcn/ui. Server Components render read-only pages; interactive estimate, measurement and calculator work uses client components calling the versioned API.
- **Application boundary:** Route handlers under `/api/v1` are the sole write/read interface for domain data that needs offline support. Validate requests with shared Zod schemas, authenticate at the route boundary, and authorize every operation against the database. Server actions are limited to online-only administrative actions.
- **Domain logic:** Framework-independent TypeScript packages hold decimal calculations, unit conversions, validation and workflow rules. UI components do not calculate quantities or prices.
- **Persistence:** PostgreSQL via Prisma. Use database transactions for multi-row estimate/approval/revision changes; `Decimal` columns for measured quantities, rates and money; UUIDs from clients for offline-created records. Add indexes/unique constraints for tenant scope, lookups, versioning and idempotency.
- **Authentication:** Email/password plus SSO, with Argon2id password hashes, secure HTTP-only same-site cookies, session rotation/revocation and rate-limited login. The SSO provider remains to be selected. Roles and department/project scopes are checked server-side; never trust a role or project ID supplied by the browser.
- **Files:** Upload directly to private S3-compatible object storage using short-lived signed URLs. Persist metadata and ownership in PostgreSQL. Verify type, size and access policy before issuing upload/download URLs.
- **Offline:** IndexedDB stores local drafts and an outbox; service worker caches the application shell, not sensitive project responses by default. Sync uses client-generated UUIDs, entity versions and idempotency keys. Conflicts are shown for user resolution; approvals require a network connection.
- **Exports/imports:** ExcelJS for spreadsheets. PDF generation runs in a controlled Chromium worker/container with a licensed embedded Bangla font. Imports are staged, previewed, validated and explicitly committed; no official rate is seeded as real data.
- **Deployment:** Vercel + managed PostgreSQL + S3-compatible private object storage. Use a separate export worker where needed. Keep secrets server-side. Run migrations as a release step, and test backup restoration.

### Proposed trust boundaries

```text
Browser / PWA
  ├─ IndexedDB drafts + sync outbox
  ├─ UI, forms and local display-unit conversion
  └─ HTTPS /api/v1 ──> Next.js route handlers
                         ├─ session authentication + authorization
                         ├─ Zod validation + domain services
                         ├─ PostgreSQL (Prisma, transactions)
                         ├─ private object storage (signed upload/download)
                         └─ export/import worker (PDF, Excel, DXF)
```

Server-side domain services remain authoritative for quantity, amount, permissions, workflow and version checks. Client calculations are previews only; submitted values are recalculated and checked on the server.

## 2. ER diagram

```mermaid
erDiagram
  USER ||--o{ USER_ROLE : has
  ROLE ||--o{ USER_ROLE : grants
  DEPARTMENT ||--o{ PROJECT : owns
  USER ||--o{ PROJECT : creates
  PROJECT ||--o{ PROJECT_ASSIGNMENT : assigns
  USER ||--o{ PROJECT_ASSIGNMENT : works_on
  PROJECT ||--o{ MEASUREMENT_SHEET : measures
  MEASUREMENT_SHEET ||--|{ MEASUREMENT_ITEM : contains
  PROJECT ||--o{ CALCULATION : calculates
  DEPARTMENT ||--o{ RATE_SCHEDULE : publishes
  RATE_SCHEDULE ||--|{ RATE_ITEM : contains
  RATE_ITEM ||--o{ RATE_HISTORY : changes
  PROJECT ||--o{ RATE_ANALYSIS : analyzes
  PROJECT ||--o{ ESTIMATE : estimates
  ESTIMATE ||--o{ REVISION : versions
  ESTIMATE ||--o{ APPROVAL : reviews
  ESTIMATE ||--o{ BOQ : prices
  BOQ ||--|{ BOQ_ITEM : contains
  PROJECT ||--o{ DRAWING : has
  DRAWING ||--o{ DRAWING_LAYER : contains
  DRAWING ||--o{ DRAWING_MEASUREMENT : measures
  PROJECT ||--o{ BBS : schedules
  BBS ||--|{ BBS_ITEM : contains
  PROJECT ||--o{ PROGRESS_REPORT : tracks
  PROGRESS_REPORT ||--o{ MATERIAL_USAGE : consumes
  PROJECT ||--o{ ATTACHMENT : stores
  USER ||--o{ AUDIT_LOG : performs
  USER ||--o{ NOTIFICATION : receives
```

`USER_ROLE` and `PROJECT_ASSIGNMENT` are explicit join models so grants/assignments can be audited and constrained. Department and project scope is checked in every query; it is not merely a UI filter.

## 3. Prisma schema blueprint

This is the proposed model inventory and field contract. It deliberately avoids committing to migration-level nullability, retention rules and provider-specific details until the open decisions below are approved. Every persisted quantity, unit rate, amount and factor uses `Decimal` (`numeric` in PostgreSQL), never Prisma `Float`.

| Prisma model | Important fields and relations | Constraints / notes |
|---|---|---|
| `User` | `id`, `email`, `name`, optional `passwordHash`, `active`, timestamps; role grants, external auth accounts, created projects, assignments | Unique normalized email; require at least one usable login method |
| `AuthAccount` | `userId`, provider, provider account ID, timestamps | Unique `(provider, providerAccountId)`; provider tokens are not stored unless the selected integration requires it, and then must be encrypted |
| `Role` | `id`, `code`, `name`; `UserRole[]` | Unique stable code |
| `UserRole` | `userId`, `roleId`, optional grant metadata | Composite unique `(userId, roleId)` |
| `Department` | `id`, `code`, `name`, active; projects, rate schedules | Unique code |
| `Project` | `id`, `code`, `name`, `type`, `client/contact`, `location/district`, `departmentId?`, dates, status, description, `createdById`, timestamps, `deletedAt?` | Unique `(departmentId, code)`; soft delete; owner and assignment authorization |
| `ProjectAssignment` | `projectId`, `userId`, assignment role, `assignedById`, timestamps | Unique `(projectId, userId)`; index both IDs |
| `MeasurementSheet` | `id`, `projectId`, sheet number, `version`, status, `formulaVersion`, creator, timestamps | Unique `(projectId, sheetNumber, version)` |
| `MeasurementItem` | `id`, `sheetId`, item number, description, `number`, `lengthM`, `widthM`, `heightM`, `quantity`, `unit`, `rate`, `amount`, deduction flag, override reason, sort order | Decimal dimensions/quantity/rate/amount; negative deductions are separate rows; override requires reason |
| `Calculation` | `id`, `projectId`, optional sheet/item link, formula key/version, inputs and steps JSON, Decimal result, unit, creator, timestamps | Inputs/assumptions and formula version are immutable snapshots |
| `RateSchedule` | `id`, `departmentId?`, authority, zone/district, schedule year, effective date, source, import date, approval state | Official schedule must identify its source; imported data is staged before approval |
| `RateItem` | `id`, `scheduleId`, item code, description, unit, Decimal price, inclusions flags for overhead/profit/VAT/tax | Unique `(scheduleId, itemCode)`; amounts-included flags prevent double charging |
| `MarketRate` | `id`, material/labour item, unit, Decimal price, district, effective date, source | Current values are backed by history, not overwritten |
| `RateHistory` | `id`, `rateItemId?`, `marketRateId?`, Decimal previous/new price, source, changedBy, changedAt | Exactly one source rate reference; append-only |
| `RateAnalysis` | `id`, `projectId`, item/unit, material/labour/equipment line snapshots, configurable additions/order, Decimal total, source references | Snapshot inputs and rate versions used |
| `Estimate` | `id`, `projectId`, estimate number, status, current revision, creator, submitted/approved timestamps | Project-scoped unique number; state transition enforced transactionally |
| `Revision` | `id`, `estimateId`, revision number, immutable snapshot, formula/rate snapshot refs, creator, createdAt | Unique `(estimateId, revisionNo)`; approved revision locked |
| `Approval` | `id`, `estimateId`, revision number, submitter, approver, decision, comments, decidedAt | Reject self-approval; one decision per approver/revision as policy permits |
| `BOQ` | `id`, `estimateId`, revision number, status, currency, totals as Decimal, timestamps | Estimate/revision-scoped; totals recomputed server-side |
| `BOQItem` | `id`, `boqId`, category, item no, description, unit, Decimal quantity/rate/amount, optional source item/rate | Unit mismatch must be surfaced; unique `(boqId, itemNo)` |
| `Drawing` | `id`, `projectId`, attachment, format, source units, calibration, import status | DXF first; original file remains private |
| `DrawingLayer` | `id`, `drawingId`, source name, mapped category, visibility | Unique `(drawingId, sourceName)` |
| `DrawingMeasurement` | `id`, `drawingId`, layer, entity reference/type, geometry snapshot, unit, Decimal result, confirmedBy | Does not enter BOQ without explicit user confirmation |
| `BBS` | `id`, `projectId`, revision, design code, rule version, status | Rules/source code version recorded |
| `BBSItem` | `id`, `bbsId`, bar mark, member, diameter mm, number, shape, lengths/hooks/bends/laps/cutting length, unit weight, total weight | Decimal lengths/weights; configurable rules and unit conversions |
| `ProgressReport` | `id`, `projectId`, report date, notes, completed quantities, creator | Project assignment required |
| `MaterialUsage` | `id`, `progressReportId`, material, Decimal quantity, unit, notes | Project/report scoped |
| `Attachment` | `id`, `projectId`, owner, storage key, file name, MIME type, byte size, checksum, createdAt | Private object key; validate access, size and file type |
| `AuditLog` | `id`, actor, action, entity type/id, timestamp, request ID, before/after summary | Append-only; avoid secrets and unnecessary personal data |
| `Notification` | `id`, recipient, type, payload, readAt, createdAt | Recipient-scoped; payload contains no authorization claims |

### Data and calculation invariants

- Persist canonical dimensions in metres and canonical mass in kilograms; persist the selected unit and display/input unit where needed for reproducibility. Unit conversions are explicit and versioned.
- Use `Decimal` with precision/scale selected per field (for example `Decimal(20, 6)` for quantities and `Decimal(20, 4)` for rates/amounts, subject to engineering review). Round at the final line using the configured unit/money rule.
- Preserve formulas, factors, assumptions, source, intermediate steps, rate snapshot and formula version with each calculation/revision.
- Distinguish an empty required dimension from zero. Reject negative dimensions/quantities except explicit deduction rows; validate physically impossible inputs.
- Store approval and revision snapshots so later rate/formula changes cannot alter a submitted or approved result.
- Use optimistic concurrency (`version`/`updatedAt`) for edits and sync. Use idempotency keys for retryable create/import/sync operations.
- Define retention and audit immutability before production. A soft delete must not erase approved evidence or audit history.

## 4. Folder structure

```text
.
├── app/
│   ├── (auth)/                 # sign-in, recovery
│   ├── (workspace)/            # authenticated desktop/mobile screens
│   └── api/v1/                 # versioned route handlers
├── components/
│   ├── ui/                     # shared primitives
│   └── domain/                 # forms, tables, dialogs by domain
├── features/
│   ├── auth/ projects/ users/ rates/ measurements/
│   ├── calculators/ boq/ estimates/ approvals/
│   ├── drawings/ bbs/ progress/ reports/
├── lib/
│   ├── auth/ authorization/ db/ http/ storage/ offline/
├── packages/
│   ├── domain/                 # framework-free domain services/types
│   ├── calculations/           # decimal formulas and unit conversions
│   ├── validation/             # shared Zod request/domain schemas
│   └── exports/                # report/Excel/PDF templates
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts                 # sample-only records, explicitly marked
├── public/
│   ├── icons/
│   └── fonts/                  # only licensed, redistributable fonts
├── tests/
│   ├── e2e/                    # Playwright user journeys
│   └── fixtures/               # synthetic, clearly non-official data
├── docs/                       # architecture, operations and user guides
└── workers/
    └── exports/                # isolated PDF/import tasks if deployment needs it
```

Keep calculation and authorization code outside page components. `features/` owns domain UI; shared packages own rules consumed by UI and API.

## 5. Module dependency diagram

```mermaid
flowchart TD
  UI[Next.js screens and PWA] --> API[Versioned REST API]
  UI --> CALC[Calculation preview package]
  API --> AUTH[Authentication and authorization]
  API --> VAL[Validation schemas]
  API --> DOMAIN[Domain services]
  DOMAIN --> CALC
  DOMAIN --> DB[Prisma / PostgreSQL]
  DOMAIN --> STORAGE[Private object storage]
  DOMAIN --> EXPORT[Import/export workers]
  AUTH --> DB
  CALC --> UNITS[Decimal + SI unit library]
  OFFLINE[IndexedDB outbox and conflict UI] --> API
  OFFLINE --> VAL
```

Dependency direction is inward: domain and calculation packages must not import Next.js, Prisma or UI code. The API adapts HTTP to domain services; persistence adapters implement data access. UI preview is non-authoritative.

## 6. API list (proposed `/api/v1`)

All endpoints require authentication except session establishment/recovery. Validate inputs and scope reads/writes by role, department and project assignment. Mutations accept an idempotency key where retries can duplicate work and a version/ETag where concurrent edits are possible.

| Area | Routes / operations |
|---|---|
| Session | `POST /auth/login`, `POST /auth/logout`, `POST /auth/refresh`, `POST /auth/password-reset` |
| Current user | `GET /me`, `GET /me/permissions` |
| Users and access | `GET/POST /users`, `GET/PATCH /users/{id}`, `GET/POST /roles`, `PUT /users/{id}/roles`, `GET/POST /departments` |
| Dashboard | `GET /dashboard/summary`, `GET /dashboard/activity`, `GET /dashboard/approvals` |
| Projects | `GET/POST /projects`, `GET/PATCH/DELETE /projects/{id}`, `POST /projects/{id}/duplicate`, `POST /projects/{id}/archive`, `GET/PUT /projects/{id}/assignments` |
| Measurements | `GET/POST /projects/{id}/measurement-sheets`, `GET/PATCH /measurement-sheets/{id}`, `POST /measurement-sheets/{id}/items`, `PATCH/DELETE /measurement-items/{id}`, `POST /measurement-sheets/{id}/recalculate`, `POST /measurement-sheets/{id}/undo` |
| Calculators | `GET /calculators/catalog`, `POST /calculations/preview`, `POST /projects/{id}/calculations`, `POST /calculations/{id}/add-to-boq` |
| Rates | `GET /rate-schedules`, `GET /rate-schedules/{id}/items`, `POST /rate-imports`, `GET /rate-imports/{id}/preview`, `POST /rate-imports/{id}/commit`, `GET /rates/search`, `GET /rates/{id}/history`, `POST /market-rates` |
| Rate analysis | `POST /projects/{id}/rate-analyses`, `GET/PATCH /rate-analyses/{id}` |
| Estimates / BOQ | `GET/POST /projects/{id}/estimates`, `GET/PATCH /estimates/{id}`, `GET/POST /estimates/{id}/boqs`, `PATCH /boq-items/{id}`, `POST /boqs/{id}/recalculate` |
| Approval | `POST /estimates/{id}/submit`, `POST /estimates/{id}/review`, `POST /estimates/{id}/approve`, `POST /estimates/{id}/reject`, `GET /estimates/{id}/revisions` |
| BBS | `GET/POST /projects/{id}/bbs`, `GET/PATCH /bbs/{id}`, `POST /bbs/{id}/items`, `POST /bbs/{id}/recalculate` |
| Drawings | `POST /uploads/presign`, `POST /drawings`, `POST /drawings/{id}/parse`, `GET /drawings/{id}/preview`, `PUT /drawings/{id}/layers`, `POST /drawings/{id}/measurements`, `POST /drawing-measurements/{id}/confirm` |
| Site progress | `GET/POST /projects/{id}/progress-reports`, `GET/PATCH /progress-reports/{id}`, `POST /progress-reports/{id}/material-usage` |
| Reports | `POST /reports` (validated type and scope), `GET /reports/{id}` (status/download URL) |
| Offline sync | `POST /sync/push`, `GET /sync/pull?cursor=...`; per-record versions, stable client UUIDs, conflict responses |
| Audit / notifications | `GET /projects/{id}/audit`, `GET /notifications`, `POST /notifications/{id}/read` |

Do not expose a generic unrestricted CRUD route. Approval, import commit, file access and sync require dedicated policy and transaction checks. Online approval must reject stale revisions and self-approval.

## 7. Screen list

1. **Access:** sign-in, password recovery, unauthorized/expired session.
2. **Workspace:** dashboard summary, recent projects/activity, pending approvals and rate updates.
3. **Projects:** searchable list; create/edit; detail with overview, team, drawings, estimate/revision, progress and activity tabs; duplicate/archive/soft-delete confirmation.
4. **Measurements:** editable measurement sheet, grouping/notes, Excel paste, undo, unit input/display, recalculation, manual override reason/history, offline and conflict states.
5. **Calculators:** categorized calculator catalog; substructure/superstructure/concrete/brick/plaster modules; formula/input/assumption/steps/result view; explicit Add to BOQ confirmation.
6. **Rates:** department schedule browser, market rate history, filters/compare, staged import preview/error/duplicate report and approval status.
7. **Rate analysis and BOQ:** analysis lines and addition order; BOQ categories, unit mismatch warning, audited editing, subtotal/additions/grand total and preview.
8. **Estimate workflow:** draft, submit, review, approve/reject with comments, immutable approved version and revision comparison.
9. **Steel/BBS:** bar schedule editor, configurable code rules, diameter summary and export preview.
10. **Drawings:** private upload, DXF parse report, layer mapping, calibrated preview, entity highlight/measure, confirmation before BOQ.
11. **Site progress:** daily reports, photos, material use, completed quantities and progress charts.
12. **Reports:** PDF/Excel selection, generated status, download and errors.
13. **Administration:** users, roles, departments, formulas/factors and source, rounding, units, templates, settings, audit logs, backup status.
14. **Cross-cutting states:** responsive navigation, loading/empty/error/success, connection/sync status, dark mode and Bangla/English language selection.

## 8. Roadmap and phase gates

The sequence below follows the requested phases. Each gate requires working tests and review before moving on.

| Phase | Scope | Exit gate |
|---|---|---|
| 1. Planning and architecture | This proposal; settle open decisions; agree data/security boundaries | Written approval of architecture and unresolved decisions |
| 2. Setup, database, authentication base | Next.js foundation, Prisma migrations, session/auth, authorization test harness, CI and environment configuration | Fresh database migration + login/authorization tests pass |
| 3. Users, roles, departments, dashboard | Administration, permission model, dashboard from persisted data | Cross-role/department access tests pass |
| 4. Projects and measurement sheet | Project lifecycle, assignments, SI storage, Decimal measurement editor, audit/undo | Realistic measurement examples and unit/rounding tests pass |
| 5. Building calculators | Substructure/superstructure modules in bounded increments; concrete, brick and plaster | Engineer-supplied hand calculations match; formula snapshots proven |
| 6. Steel and BBS | Configurable code rules, bar schedule and summaries | Independently checked BBS and diameter-weight cases pass |
| 7. Rates, analysis, BOQ, PDF/Excel | Staged imports, source-backed rate libraries, snapshots, rate analysis, BOQ, exports | No invented rates; included-cost logic, import errors and exports verified |
| MVP field validation | Run with a real, authorized project using validated rates and an engineer-reviewed workflow | Documented field feedback and corrected high-priority issues |
| 8. Approval, revisions, site progress | Workflow, locks, rate snapshots, comments, site reports | No self-approval; revisions preserve approved results |
| 9. Road estimation | Chainage, cross-sections, separate cut/fill and layer thickness convention | Survey/cross-section examples independently checked |
| 10. DXF | Parsing, layer mapping, calibration, user confirmation and limitations | Supported entity fixtures pass and unsupported entities are reported |
| 11. Offline sync/PWA | Drafts, outbox, conflict resolution, update/install behavior | Offline/online and conflict scenarios pass without lost updates |
| 12. Security, E2E, deployment | Threat-focused tests, backup/restore, observability and deployment documentation | Security review, restore drill, E2E and release checklist pass |

## 9. Risk assessment

| Risk | Impact | Mitigation / gate |
|---|---|---|
| Incorrect or ambiguous engineering formula/convention | Unsafe or materially wrong estimates | Require engineer-reviewed examples, version formulas, show inputs/steps, never mark unverified calculators complete |
| Floating-point drift or premature rounding | Incorrect totals across many line items | Decimal end-to-end, explicit rounding configuration, boundary and large-value tests |
| Official rate provenance/inclusion ambiguity | Wrong bids or duplicate overhead/tax | No fabricated schedules; store source/year/effective date/inclusion flags; staged review and duplicate detection |
| Authorization leakage across projects/departments | Exposure or tampering with government/project data | Server-side policy on every endpoint/query, deny by default, object-level tests, private signed files |
| Approved values changing after rate/formula updates | Audit and contractual disputes | Immutable revisions and rate/formula snapshots; transactional approval; audit evidence |
| Offline conflict silently overwrites work | Lost measurements and distrust | Version checks, idempotent sync, visible conflict resolution, no silent last-write-wins |
| Bangla PDF font or shaping failure | Unusable formal reports | Licensed embedded font, Chromium rendering tests with Bangla conjunct fixtures and visual checks |
| DXF unit/layer/entity ambiguity | Incorrect takeoff from drawings | Require calibration when units are missing, report unsupported entities, user mapping and explicit confirmation |
| Upload abuse or data exposure | Malware, storage cost or sensitive file disclosure | Private object storage, signed short-lived URLs, size/type checks, authorization, malware scanning policy |
| Scope too large for a reliable MVP | Delayed release and unverified modules | Phase gates, constrained MVP, no fake completion, field-test before subsequent advanced modules |
| Backup exists but cannot be restored | Permanent data loss | Scheduled backups and recurring isolated restore drills, documented RPO/RTO decision |
| Unlicensed fonts/conversion dependency | Legal or deployment risk | Confirm licenses and use separate licensed converter only if later approved |

## 10. Testing strategy

- **Unit tests (Vitest):** Decimal arithmetic, each formula and formula version, required/blank/zero/negative dimensions, SI/display conversions, deductions, final rounding, mix ratios, wastage separation, cost-inclusion logic and invalid units.
- **Golden engineering cases:** Store hand-calculated examples supplied and signed off by an engineer. Compare line-level intermediate values as well as final values; tests do not establish engineering correctness without that review.
- **Property/boundary tests:** Dimensions scale as expected, count/length/area/volume dimensionality, large values, precision limits, rounding boundaries, invalid ratios and no NaN/infinity values.
- **API/integration tests:** PostgreSQL-backed constraints and transactions, permissions by role/department/project, self-approval rejection, stale-version conflict, idempotent retry, import preview/commit and revision locking.
- **Offline tests:** IndexedDB draft persistence, queued create/update idempotency, reconnect, out-of-order changes, duplicate retries, explicit conflict resolution and approval blocked offline.
- **File/export tests:** Upload authorization/type/size checks; Excel structure and totals; PDF totals/page numbers and visual fixtures for Bangla text; unsupported DXF entities and unit calibration.
- **E2E (Playwright):** Critical flows across desktop and mobile viewport: sign-in/access denial, create project, measurement and calculator to BOQ, import preview, estimate submit/review, approved snapshot, report export, offline conflict and resume.
- **Operational/security checks:** Dependency and secret scanning, rate-limit/session checks, private object access, audit coverage for sensitive mutations, migration-from-empty and backup restore rehearsal.
- **Quality gate:** ESLint/Prettier, typecheck, focused Vitest tests per module, integration tests, then Playwright for release. No module is declared complete with failing tests or unreviewed engineering examples.

## 11. Decisions and approval

**Phase 1 is approved.** The following choices are confirmed:

1. **Authentication:** email/password plus SSO. The SSO provider is not yet selected.
2. **Hosting:** Vercel + managed services, with private S3-compatible object storage.
3. **Organization boundary:** shared installation with strict department-scoped data access.
4. **Currency:** BDT only for the initial release.

Before any calculator or rate module can be treated as engineering-verified, a qualified reviewer must provide/sign off hand-calculated examples, unit conventions, brick dimensions, design code, hook/lap/bend rules and rounding policies. The response “ok” does not identify a reviewer or provide those source examples. MVP field validation also requires a real project and approved rate schedule; no official rates will be fabricated.

Phase 1 is complete. Phase 2 has not started; begin it only when requested. Select the SSO provider and identify the engineering reviewer/source examples during Phase 2 planning.
