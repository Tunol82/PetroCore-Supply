# PetroCore Supply vs PetroCore Supply V2: engineering comparison

| Field | Detail |
|---|---|
| Date | 2026-11-22 |
| Scope | Read-only review of `Tunol82/PetroCore-Supply-V2` at commit `f8cfc1c` against this repository as reviewed at `d0a0a21` |
| Method | Cloned V2 to a temp folder; measured source, migrations, tests, CI and dependencies; read the schema, RLS, functions, test harness and page patterns. Nothing in V2 was changed. |
| Question | Strengths, limitations, structure, architecture, scalability, maintainability and other world-class engineering criteria, plus what each app should adopt |

Both applications solve the same business problem for petroleum haulage and sales. They are not two versions of the same code path: they are two different engineering philosophies.

- **Current Supply** is a **typed, server-rendered product** with a design system, server actions, validation at every command boundary, and a large application test suite.
- **V2** is a **database-first product** where 183 SQL functions carry the rules, the browser talks to Postgres through PostgREST, and a 30-file SQL suite proves the database behaves correctly.

The short verdict: **current Supply is the stronger product and application-engineering base; V2 is the stronger database and verification reference.** Neither is universally superior, and the best target borrows from both.

## 1. Measured snapshot

All counts were taken on 2026-11-22 from the working trees. Line counts include tests inside `src` / `web/src`.

| Metric | Current Supply | V2 |
|---|---:|---:|
| Framework | Next 16.4, React 19 | Next 15.5, React 19 |
| App source | 127 files, 25,639 lines | 60 files, 5,664 lines |
| TSX / TS split | 74 files, 18,225 lines / 53 files, 7,414 lines | 46 files, 5,145 lines / 14 files, 519 lines |
| Routes / pages | 33 app pages (incl. 2 print) | 35 client pages (incl. print, invoice, platform) |
| Server components | Yes, the default | None: 35 of 35 pages are `"use client"` |
| Server actions | 16 files | 0 |
| Direct table access | 338 `.from()` calls | Client queries plus RPC |
| RPC calls | 43 | 98 |
| Runtime dependencies | Next, React, Supabase, zod and more | 5: Next, React, React DOM, `@supabase/ssr`, `supabase-js` |
| Migrations | 41 files, 6,541 lines | 36 files, 6,414 lines |
| Tables | 56 | 51 |
| Functions | 65 | 183 |
| RLS policies | 110 | 78 |
| Triggers | 53 | 82 |
| Indexes | 95 | 46 |
| `security definer` functions | 64 | 174 |
| Unit / component tests | 13 files, 194 tests | None |
| Database tests | None | 30 files, 5,339 lines, about 1,300 checks (750 `test.ok`, 550 `test.fails`) |
| Browser tests | 7 public flows + 3 authenticated specs | 1 spec against a fake Supabase, plus offline and alerts harnesses |
| CI jobs | Lint, typecheck, unit, build, e2e | Database tests on Postgres 16, typecheck, lint, offline, alerts, e2e; **no production build** |
| Documentation | 23 files | 4 files |
| Service-role use in the web app | 17 references | 0 |
| Security headers | Configured | None |
| Error / loading boundaries | 2 | 0 |

## 2. Architecture at a glance

### Current Supply

```mermaid
flowchart LR
  B[Browser / installable PWA] -->|Server Components and Server Actions| N[Next.js 16 app]
  N -->|user JWT, RLS| DB[(Supabase Postgres)]
  N -->|scoped service role| DB
  N --> S[(Storage: delivery evidence)]
  DB --> F[65 functions, 110 policies, 53 triggers]
  N --> M[Typed domain modules + zod]
  M --> N
```

The browser asks the Next.js server for pages. Pages read through the user-scoped client, so RLS applies. Mutations go through server actions that re-check the session, the tenant, the permission and the payload before writing. A small number of privileged flows (invitations, platform administration, impersonation) use the service role behind explicit guards.

### V2

```mermaid
flowchart LR
  B[Browser: all client components] -->|supabase-js with user JWT| API[PostgREST and RPC]
  API --> DB[(Supabase Postgres)]
  DB --> F[183 functions, 78 policies, 82 triggers]
  B -.->|localStorage queue with idempotency keys| Q[Offline capture]
  Q --> API
  C[Cron caller with shared secret] --> R[/api/cron/alerts/]
  R --> DB
```

Every page is a client component. It fetches through PostgREST or calls an RPC, and the database decides what the user may see and do. There is no privileged server tier in the web app at all. Offline field entries are queued in the browser and replayed later with an idempotency key.

## 3. Where V2 is stronger

### 3.1 Database rules are centralised and actually tested

This is V2's biggest advantage.

- 183 functions, 82 triggers and 78 policies in `supabase/migrations/`.
- The rules live next to the data: approval limits, FIFO, landed cost, dip interpolation, trip closure, last-administrator protection and audit immutability are all enforced in SQL.
- `scripts/test-db.sh` creates a throw-away database, applies every migration and runs 30 test files (about 1,300 checks: 750 positive assertions and 550 negative "must be refused" checks) on plain Postgres.
- `supabase/tests/00_supabase_stub.sql` supplies only the small Supabase surface the migrations need: `auth.users`, `auth.uid()`, `auth.jwt()`, the API roles, and a storage stub.
- CI runs that suite on Postgres 16 with a service container and no cloud project, so it is fast, deterministic and free.

The tests cover things application tests usually miss: cross-tenant reads and writes, role gates, last-admin protection, audit immutability, MFA step-up, FIFO ordering, approval thresholds, P&L arithmetic and discharge evidence. Examples: `supabase/tests/10_foundation.test.sql`, `260_mfa.test.sql`, `280_approval_limits.test.sql`, `250_general_ledger.test.sql`.

Current Supply has no equivalent. Its RLS policies, triggers and SQL functions are only exercised indirectly through the UI or the Supabase client, which is exactly where subtle tenant-isolation bugs hide.

### 3.2 A stricter database security posture

- The foundation migration starts by revoking all API grants, then grants exactly the columns and functions the API needs; later migrations add narrow grants (`20261120000001_foundation.sql`).
- Platform tables (`platform_admins`, `platform_settings`, `tenant_counters`) have RLS enabled, **no policies and no grants**. They are reachable only through `security definer` functions.
- 183 function definitions set `search_path = ''`; the 174 `security definer` functions fully qualify every name, removing a classic escalation vector.
- Audit rows are append-only and not writable through the API.
- The last active member-manager guard is a **deferred constraint trigger**, so a multi-statement admin swap is judged at commit rather than mid-transaction.
- **MFA is enforced in the database.** Migration 33 makes `app.is_member` and `app.has_permission` return false for an enrolled user whose session is only `aal1`. A password-only session sees no company data even if it bypasses the UI (`20261120000033_mfa_step_up.sql`).
- **Zero service-role usage in the web app.** There is no elevated key to leak or misuse. Even invitation email goes through a route handler that calls the database as the signed-in user, and sends only after the RPC succeeds (`web/src/app/api/invite/route.ts`).

Current Supply is good here but relies more on application discipline: its platform MFA check is in `src/modules/platform/authorization.ts` (`canEnterTenant`), and 17 service-role references mean a missed guard has a wider blast radius. RLS is strong, but the service role bypasses it by design.

### 3.3 Richer operational domain coverage

V2 already contains modules current Supply does not:

| Capability | V2 | Current Supply |
|---|---|---|
| Versioned compartment calibration charts and dip interpolation | Yes | No (design agreed, not built) |
| General ledger and stock ledger | Yes | No |
| Customer invoicing, write-offs, payment allocations and receivables ageing | Yes | Partial (sales orders, payments; no receivables ageing) |
| Scheduled alert job with recipients and a shared secret | Yes | In-app "needs attention" only |
| Compliance documents with expiry warnings | Yes | No |
| Truck incidents | Yes | No |
| Customer location requests, trip stops | Yes | Partial |
| Offline capture with idempotency keys | Yes | No (PWA shell only) |
| Attachments as a general evidence mechanism | Yes | Delivery evidence only |

The calibration design is particularly relevant to the agreed roadmap: one active chart per compartment, immutable chart versions, points stored separately, interpolation that rejects out-of-range dips, and loading records that keep the exact chart version used. Current Supply's dip-chart work should reuse these invariants.

### 3.4 Offline capture is a real field feature, not a checkbox

`web/src/lib/offline-queue.ts`:

- queues only three RPCs: `record_loading`, `record_delivery`, `record_truck_expense`;
- stores a per-entry idempotency key (`p_idem`) so a retry cannot double-post;
- keeps the queue per user and per tenant;
- distinguishes "no connection, retry later" from "server refused, needs a person";
- drops entries on sign-out and exposes a storage event so other tabs update.

For depots and trucks with poor connectivity this is materially better than an offline page. Current Supply should copy the pattern, including the idempotency key, when it adds offline posting.

### 3.5 Small pages and a small dependency surface

- V2 pages average 125 lines and the largest is 265. Current Supply pages average 372 lines and the largest is 1,097 (all 33 pages, including print views).
- Five runtime dependencies in total (Next, React, React DOM, `@supabase/ssr`, `supabase-js`); no zod, state or form libraries.
- One `ui.tsx` module holds the shared primitives.

This makes V2 quick to scan and cheap to run, though it trades away layering (see 4.1).

### 3.6 Operability details worth stealing

- `docs/PRD-CHECK.md` maps requirements to implementation evidence, which is better than a prose status note.
- `docs/GO-LIVE.md` is a concrete release checklist.
- `test:offline` and `test:alerts` run TypeScript harnesses with stubs, so the offline queue and the cron alert job are tested without a browser or a cloud project.
- The cron endpoint is public on purpose, returns 401 without its own secret, and is excluded from the auth middleware.

## 4. Where V2 is weaker, and weaknesses both share

### 4.1 No type safety at the data boundary

- No generated Supabase types.
- 98 untyped `.rpc()` calls; results are trusted by shape.
- 1 `any`, plus hand-written page types that are not checked against the database schema, so shapes can drift silently.
- No zod or equivalent validation before a write. The database validates, which is good, but the user gets database error strings rather than field-level messages.

A rename or a signature change is caught only if a test happens to call it. Current Supply's zod schemas and typed modules are stronger here, even though it also lacks generated database types.

### 4.2 Thin UI verification

- One `app.spec.ts` of about 2.5 KB against a fake Supabase.
- No component or unit runner for the web app.
- 35 pages, including money, approvals, invoicing and reconciliation, covered by one browser spec.
- No production build in CI. `next build` is never exercised, so a build-only regression can reach `main`.
- E2E runs `next dev`, not a production build.

Current Supply runs lint, typecheck, 194 unit tests, a production build and 7 public Playwright tests on every pull request, plus a nightly authenticated suite.

### 4.3 Every page is client-rendered

All 35 pages are `"use client"`. Consequences:

- data is fetched after hydration, so first paint is a shell and slow connections see loading states;
- the page-level permission check is a client-side `can()` for hiding UI; the real guard is RLS plus permission checks inside each RPC, which is sound, but there is no server-side page gate;
- session refresh and redirects depend on middleware;
- no streaming or server-side caching;
- larger JavaScript payload per route.

For an internal operations tool this is survivable, but it is a structural limit on performance and on defence in depth.

### 4.4 Large migrations are a shared weakness

V2's largest migrations are 589, 527 and 413 lines; current Supply's largest is 559. Both mix schema, functions, policies, grants and sometimes seed data in one file. V2 has slightly fewer files (36 versus 41), but this is not a decisive difference between the two apps.

The improvement applies to both: future migrations should separate table creation, `security definer` functions, grants and policies. It matters more for V2 because its functions carry the product rules.

### 4.5 Weak browser hardening and resilience defaults

- No security headers: no CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy` or `Permissions-Policy`.
- No `error.tsx`, `not-found.tsx`, `global-error.tsx` or route-level loading files.
- No health endpoint.
- No structured logging or error reporting.
- `next lint` is deprecated and removed in Next 16; V2 still uses it on Next 15.

### 4.6 The SQL test harness is good but not machine-readable

`test.ok(boolean, message)` raises on failure and prints `ok - ...` notices. That is simple and dependency-free, but:

- there is no assertion count or TAP-style summary;
- the run stops at the first failure, so you do not see the full failure set;
- CI has to parse notices or rely on exit status only;
- there is no coverage of every table's grants or policy shape beyond what each test happens to attempt.

Adopt the idea, not the exact harness. pgTAP or a small wrapper that counts and reports would be better.

### 4.7 Documentation and decision history are thin

Four documents for 51 tables, 183 functions and 35 pages. `docs/decisions.md` is a useful table, but there is no ADR trail for individual schema or security choices, no role matrix, no runbook beyond go-live, and no handover document. Current Supply's 23 documents are a real asset.

### 4.8 Domain gaps V2 still has

Its own `docs/PRD-CHECK.md` and commit history acknowledge partial areas: per-customer history, category/day/week expense splits, remaining physical quantity on a truck, some evidence and analysis flows. Its newer modules are broad but shallower than current Supply's procurement and trip P&L.

## 5. Where current Supply is stronger

### 5.1 Layered, typed application code

- `src/modules/*` holds domain types, validation and pure logic; `src/app/**/actions.ts` holds commands; pages compose primitives.
- zod schemas sit at every command boundary, so bad input is rejected before the database and errors are field-level.
- 194 unit tests cover validation, pricing, allocation, permissions, date and formatting rules.
- Server components keep privileged reads on the server.

### 5.2 A consistent product shell

- Shared shell, page header, cards, tables, tabs, status toggles, toasts, unsaved guard and form drafts.
- Dense tabbed modules with one consistent shell across all screens.
- Print layouts for waybills and transporter invoices.
- PWA manifest, icons, service worker and an offline page.

V2's `ui.tsx` is serviceable and its role-aware tabbed navigation is sound, but current Supply's primitives produce a more coherent product with less per-page markup.

### 5.3 Deeper procurement and trip economics

- Purchase orders, supplier products and depots, three-way match with supplier invoice pricing, price and value variance.
- FIFO allocations, landed cost, cost components, reservations and issues.
- Trip P&L with volume chain, costs, odometer, compartment split and quoted haulage.
- Fleet spend by loading cycle and by day, including haulier invoices.
- Configurable approval thresholds, charge categories and operating policies.

V2 has FIFO and landed cost, but its procurement and trip-cost model is less granular.

### 5.4 Tenant and platform administration

- Editable role permissions with grouped checkboxes, before/after audit and last-admin/self-lockout guards.
- Read-only role preview.
- Full impersonation with write access and session records (DR-27).
- Member invitation, deactivation and reactivation.
- Locations CRUD with usage counts and archive semantics.
- Derived truck capacity from compartments.
- A read-only Director audit page.

V2 has a platform console and six seeded roles, but not this level of tenant self-service or impersonation.

### 5.5 Verification breadth

- 7 public Playwright tests on every pull request, plus 3 authenticated specs (P0) on a nightly/manual job against a dedicated Supabase project with a seeded tenant and role accounts.
- Lint, typecheck, unit, build and e2e gates.
- Security headers.
- Health endpoint.
- 23 documents, including a handover, decision register and test-user matrix.

### 5.6 Current Supply's own weak spots

Be honest about these, because they define the adoption plan:

1. **No database test suite.** The largest gap by far.
2. **Too much query logic in pages.** 338 `.from()` calls invite duplication, N+1 reads and inconsistent filters.
3. **Service-role sprawl.** 17 references; each is a guard that must never be missed.
4. **No generated database types.** Row shapes are hand-written per page (`type Truck`, `type Location`, ...), so schema drift is silent.
5. **P1 flows are manual.** No authenticated coverage of trip P&L, closure, invitation or impersonation.
6. **Large page modules.** Several exceed 600 lines and the largest is 1,097, mixing data access, presentation and derived calculations.
7. **No offline posting.** The PWA shell is installable but not useful without a connection.
8. **No scheduled alerts.** Attention queues are computed on page load.
9. **No DB-enforced tenant MFA step-up.** Platform MFA is app-level; tenant users can enrol but are not forced to step up.
10. **Sparse error boundaries.** Two boundaries for 33 routes.

## 6. Domain coverage matrix

| Area | Current Supply | V2 | Verdict |
|---|---|---|---|
| Tenancy and RLS | Strong, 110 policies | Strong, 78 policies, stricter grants | V2 slightly ahead on grants; current ahead on policy breadth |
| Roles and permissions | Editable, grouped, previews, guards | Six seeded roles, catalogue, DB guard | Current ahead on UX; V2 ahead on DB enforcement |
| Audit | App-written plus trigger coverage | Trigger-based, append-only, broad | V2 ahead |
| MFA | Optional enrolment; platform gate in app | DB-enforced step-up for enrolled users | V2 ahead |
| Procurement | POs, supplier catalogue, 3-way match, variances | Procurements, landed cost, FIFO | Current ahead on controls |
| Inventory | Batches, reservations, issues, movements, FIFO | Depot stock, inventory ledger, adjustments, FIFO | Split: current richer reservations; V2 richer ledger |
| Fleet | Transporters, trucks, compartments, drivers, derived capacity | Same plus calibration charts | V2 ahead on calibration |
| Dip charts | Designed, not built | Versioned charts, interpolation, chart snapshot on loading | V2 ahead |
| Trips and P&L | Compartment split, quoted haulage, costs, odometer | Trips, stops, loadings, reconciliations, P&L | Current ahead on economics |
| Expenses | Loading and trip costs, categories, spend views | Truck and depot expenses, receipts, categories | Split |
| Sales and receivables | Orders, deliveries, payments | Invoices, lines, write-offs, allocations, ageing | V2 ahead on receivables |
| General ledger | No | Yes | V2 ahead |
| Approvals | Thresholds, policies, workflows | Approval limits and approval records | Split |
| Alerts | In-app queues | Scheduled job, recipients, email | V2 ahead |
| Offline | Shell only | Queued capture with idempotency | V2 ahead |
| Compliance and incidents | No | Documents with expiry, incidents | V2 ahead |
| Evidence | Delivery evidence | General attachments plus discharge evidence | V2 broader; current deeper on delivery |
| Platform administration | Impersonation, sessions, audit | Platform console, tenant creation | Current ahead on support tooling |
| Printing | Waybill and transporter invoice | Waybill and invoice | Comparable |

## 7. Scorecard

Ratings are 1-5 and reflect fitness for a multi-tenant, money-handling operations product, not code volume.

| Dimension | Current Supply | V2 | Rationale |
|---|---:|---:|---|
| Architecture clarity | 4.0 | 3.0 | Current has clear layers; V2 is coherent but page-heavy, with rules split between pages and SQL |
| Domain model depth | 4.5 | 4.0 | Current wins procurement, trips, fleet spend; V2 wins calibration, ledger, receivables |
| Data integrity | 3.5 | 5.0 | V2's constraints, triggers, grants and DB tests are materially stronger |
| Security | 4.0 | 4.5 | V2 wins DB MFA, zero service role, strict grants; current wins headers and server-side gates |
| Type safety | 4.0 | 2.0 | zod and typed modules versus untyped RPC and hand-written row types |
| Test depth | 3.0 | 5.0 | V2's 1,300 DB checks versus none; current has 194 app tests |
| Test breadth | 4.0 | 2.0 | Current covers UI and auth; V2 covers one thin browser path |
| Scalability | 3.5 | 4.0 | V2's RPC round trips beat 338 per-page queries, but concentrate CPU in one database |
| Maintainability | 4.0 | 3.0 | Current's modules, docs and action layer versus V2's 183-function SQL surface and page-level logic |
| Operability | 4.0 | 3.5 | Current wins build/health/PWA; V2 wins DB CI, cron alerts and offline |
| UX | 4.0 | 3.0 | Current's shell and interaction polish are stronger; V2's client loading states and dense forms are weaker |
| Documentation | 4.5 | 2.5 | 23 documents versus 4 |
| Delivery confidence | 3.5 | 3.5 | Different risks: current risks DB regressions; V2 risks UI and build regressions |
| **Overall** | **3.9** | **3.6** | Current is the better product base; V2 is the better database reference |

## 8. What current Supply should adopt from V2

Ordered by value, with rough effort.

### P0 - close the verification gap (2-3 days)

Port V2's database test approach:

1. Add `supabase/tests/00_supabase_stub.sql` (adapted) and a `scripts/test-db.ps1` / `.sh` that creates a throw-away database, applies migrations in order, then runs tests.
2. Add a GitHub Actions job using `postgres:16` as a service container.
3. Start with the highest-risk invariants:
   - tenant isolation on every table with `organisation_id`;
   - permission gates on stock, money, approvals and closure;
   - last-admin and self-lockout guards;
   - audit immutability;
   - derived truck capacity and compartment constraints;
   - FIFO allocation order and landed-cost arithmetic;
   - trip closure and approval thresholds.
4. Prefer a harness that counts assertions and reports all failures, not V2's stop-at-first `test.ok`.

### P0 - generate and use database types (1-2 days)

- Run `supabase gen types typescript` into `src/shared/lib/supabase/database.types.ts`.
- Type the server and browser clients with `Database`.
- Replace hand-written page row types incrementally.
- Add a CI check that regenerates and fails on drift.

This fixes the same weakness V2 has, and it is cheaper to do now than after more modules land.

### P0 - move money and stock invariants into the database (ongoing)

Keep zod at the edge, but make the database the final authority for:

- approval thresholds and who may approve;
- stock movement signs and non-negative balances;
- trip closure completeness;
- invoice matching totals;
- FIFO consumption and landed cost;
- archive-instead-of-delete rules.

Use V2's pattern: `security definer` with `search_path = ''`, explicit `revoke`/`grant`, deferred constraint triggers where multi-statement changes must be judged at commit.

### P1 - offline capture with idempotency (3-5 days)

Copy `web/src/lib/offline-queue.ts` into a typed module:

- allow only loading, delivery and expense commands;
- require an idempotency key on each queued command and enforce it in SQL;
- queue per user and tenant;
- distinguish retryable network failures from refusals;
- show a queue banner and a manual retry;
- test with a stub harness like V2's `tests/offline`.

### P1 - scheduled alerts (2 days)

- Add `alert_recipients` and an alert query.
- Add a route handler protected by a shared secret (not a user session).
- Schedule it externally.
- Reuse the existing "needs attention" queries so the email and the home page agree.

### P1 - tenant MFA step-up in the database (1-2 days)

Current platform MFA is app-level. Add an `app.mfa_ok()`-style predicate and make `has_permission` return false for enrolled users at `aal1`, mirroring V2 migration 33. Keep the enrolment optional per tenant until the owner decides otherwise.

### P1 - calibration charts (3-5 days, after units are confirmed)

Use V2's invariants, not its UI:

- one active chart per compartment;
- immutable chart versions and points;
- interpolation that rejects dips outside the chart;
- loading and discharge records store chart id, version and both dips;
- Super Admin activation and time-bound waivers remain the reserved actions already agreed.

### P2 - receivables and ledger depth (2-3 weeks, decision-gated)

If the owner wants statutory accounting, V2's `invoices`, `invoice_lines`, `invoice_writeoffs`, `payment_allocations`, `inventory_ledger` and general-ledger tests are a useful starting model. Do not import them wholesale: current Supply's sales and payment model differs, and the accounting treatment is still decision-gated.

### P2 - compliance documents and incidents

Lower urgency, but V2's expiry model and document types are a clean template.

## 9. What V2 should adopt from current Supply

If V2 continues in parallel, these are its highest-value improvements:

1. **Generated types and typed RPC wrappers.** Define a contract per RPC and validate inputs in the browser or a thin server layer.
2. **A real browser suite.** More than one spec, seeded tenant, role-based accounts, and a production build in CI.
3. **Security headers and error boundaries.** CSP, `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, plus `error.tsx` and `not-found.tsx`.
4. **Split large migrations further.** Keep one concern per migration so review and rollback are practical.
5. **Server-render the data-heavy pages.** Convert list and detail pages to server components so the first paint contains data and page-level permissions are checked on the server.
6. **Adopt the permission editor and guards.** Current Supply's grouped editor, before/after audit and self-lockout UX is better than a raw role table.
7. **Add impersonation with attribution.** Support and forensics need a written record of who acted for whom.
8. **Extract a design-system layer.** `ui.tsx` is a good start; add table, dialog, toast, unsaved-guard and form-field primitives so pages stay declarative.
9. **Write the missing docs.** ADRs per decision, a role matrix, a runbook, and a handover.
10. **Add a health endpoint and structured logging.** Operability is currently a gap.

## 10. Recommended target architecture

The best of both is not a rewrite. It is current Supply with V2's database discipline:

```mermaid
flowchart TB
  UI[Next.js server components + small client islands]
  ACT[Server actions: auth, tenant, permission, zod]
  DOM[Typed domain modules: pricing, allocation, trips, dips]
  DB[(Postgres: constraints, triggers, RLS, security definer)]
  T[DB test suite on Postgres 16]
  E2E[Authenticated Playwright P0/P1]
  CRON[Scheduled alerts with secret]
  OFF[Offline queue with idempotency]

  UI --> ACT --> DOM --> DB
  UI --> DB
  DB --> T
  UI --> E2E
  CRON --> DB
  OFF --> ACT
```

Principles:

1. **One source of truth per invariant.** If the database can enforce it, it should; the application validates for UX, not for safety.
2. **Thin pages, rich modules.** Pages fetch and compose; calculations and rules live in `src/modules/*`.
3. **Typed at every boundary.** Generated database types, zod at commands, typed RPC wrappers.
4. **Test the database directly.** Every new table, policy, trigger or function ships with a SQL test.
5. **Narrow privilege.** Service role only where unavoidable, always behind one audited guard; prefer user-scoped clients and RPCs.
6. **Offline is a first-class path.** Every field command that can be captured offline needs an idempotency key and a deterministic replay.
7. **Operate it.** Health, logs, alerts, build in CI, error boundaries, documented runbooks.

## 11. Risks and decision gates

- **Do not copy V2's client-only architecture.** It works because the RLS and function layer is unusually complete. Current Supply's server actions and service-role flows would become unsafe if moved to the browser.
- **Do not import V2's ledger or receivables before the accounting decision.** Statutory treatment, VAT and revenue recognition are still open.
- **Calibration units and import format remain unconfirmed.** The schema can be built with millimetres and `dip_mm,volume_l`, but the owner should confirm before data entry.
- **Per-action impersonation attribution still needs JWT claim work.** V2 offers no shortcut here.
- **A database test suite will initially fail.** Expect to find real RLS or trigger gaps; budget time to fix them rather than weakening the tests.
- **Both apps lack generated types.** Fixing that in current Supply is a prerequisite for confident refactoring.

## 12. Bottom line

- **V2's strengths** are database integrity, security discipline, real SQL tests, offline capture, calibration charts, ledger and receivables depth, and a small dependency surface.
- **V2's limitations** are untyped data access, client-only rendering, thin UI tests, no production build in CI, missing browser hardening and thin documentation. Both apps share large mixed-concern migrations.
- **Current Supply's strengths** are typed modules, zod validation, server rendering and actions, a coherent design system, deeper procurement and trip economics, strong tenant administration and impersonation, broad verification and 23 documents.
- **Current Supply's limitations** are the absence of database tests, query logic in pages, service-role sprawl, hand-written row types, manual P1 flows, no offline posting and no scheduled alerts.

The fastest route to a world-class application is: **keep current Supply's product and layering, and adopt V2's database tests, database-enforced rules, generated types, offline idempotency, scheduled alerts and DB-level MFA.** That combination is stronger than either repository on its own.

## Appendix: how to reproduce the measurements

```powershell
# V2 (read-only clone)
git clone --depth 1 https://github.com/Tunol82/PetroCore-Supply-V2.git $env:TEMP\opencode\PetroCore-Supply-V2

# Counts used in this document
(Get-ChildItem <repo>\web\src -Recurse -File -Filter *.tsx).Count
(Get-ChildItem <repo>\supabase\migrations -File -Filter *.sql).Count
(Get-ChildItem <repo>\supabase\tests -File -Filter *.sql).Count
Select-String -Path <repo>\supabase\migrations\*.sql -Pattern "create policy" -AllMatches
Select-String -Path <repo>\web\src\**\*.ts,<repo>\web\src\**\*.tsx -Pattern "\.rpc\(" -AllMatches
```

Database tests for V2:

```bash
PGHOST=localhost PGPORT=5432 PGUSER=postgres ./scripts/test-db.sh
```
