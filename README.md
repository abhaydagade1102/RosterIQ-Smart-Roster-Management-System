# RosterIQ — Smart Roster Management System
DataStraw AI + Tech internship assessment | Abhay Nitin Dagade

RosterIQ is a browser-based operations planning tool using a server-side integral maximum-flow scheduling engine, independent validator, and persistent SQLite-compatible relational data. It is a deterministic optimization system, not an LLM, not machine learning, and not Google OR-Tools. The original proposed Python/React stack was replaced with a dependency-free Node/JavaScript implementation compatible with the hosting environment.

## Run locally
Requirements: Node.js 24+ (built-in node:sqlite). No install or paid API needed.
```sh
npm test
npm run build
npm run validate
npm start
```
Visit http://localhost:4173. The local server creates .local/rosteriq.sqlite on first run, applies the schema, and seeds a fictional workspace on first demo sign-in. To use another location set DB_PATH and PORT in the shell (see .env.example; the local script does not load .env automatically). Delete only your own local database if you intentionally want to reset all local workspaces.

## Hosted deployment
The application is a Cloudflare Worker with D1 binding DB. The build produces dist/server/index.js and dist/.openai/hosting.json; the hosting workflow applies the SQL migrations in drizzle/. No external service credentials are needed. For an independent Cloudflare deployment create a D1 database, configure a wrangler.jsonc with main dist/server/index.js, compatibility_date, and d1_databases binding DB and database_id, apply the SQL migration with Wrangler, and deploy. These alternative deployment commands have not been run. The source may be pushed to a public GitHub repository by the candidate (do not commit runtime data or credentials). Site-specific manifest identity is only for the current hosted site; remove it from independent copies.

## User workflow
1. Sign in to a new demo workspace; January 2027 is seeded and published automatically.
2. Configure employees, pods and leads, brands, processes, working rules, assignments, holidays and absences. Add/edit/remove through the relevant sidebar page. Foreign keys prevent deletion of referenced records; deactivate employees when preserving their references.
3. Choose any month and Generate roster. Review company, pod, brand, process and employee views. Working slots use 30-minute units, and coverage views distinguish fully staffed, partially staffed and closed.
4. Select a cell to inspect and add or remove individual allocations; a new draft is made and revalidated. Conflict center gives affected date, process, shortfall and candidate backups. Publishing is blocked if any mandatory conflict remains.
5. Leave impact: choose an employee on a date with work, simulate approved leave and check impacted processes and candidate backups. Apply creates a persisted absence and a new repaired draft, preserving other dates. A repair can be applied even if gaps remain but such drafts cannot publish.
6. History retains previous versions; CSV export includes allocated slots and non-working statuses. Existing history is validated against current configuration, not a frozen historical configuration snapshot.

## Data and exact scheduling constraints
The seed has 36 employees, 25 brands, five pods with leads, six process types, 100 brand-process rules. Exactly 20/25 brands have one primary employee; 3 have two and 2 have three. Backup authorization does not increase primary headcount. Some shared processes require two concurrent resources. Cross-brand backup eligibility, three operating calendar patterns, staggered shifts, absences and sample holidays are modeled. Friday January 15 is available for scenario testing; select a worker with W in its roster cell.
Relational tables: workspaces, pods, employees, brands, processes, rules, assignments, absences, holidays, rosters, roster_days. The rule and assignment junctions express many-to-many eligibility. Foreign keys, unique joins, indexed workspace/month and SQL checks enforce integrity. Daily roster version rows store slot arrays and rest lists as JSON; master entities are normalized. Authenticated accounts and sessions isolate demo workspaces. Workspaces persist server-side and may be re-entered using their private credentials. See Version 2 below.

Each day is an integral capacitated flow network:
- source -> employee: daily productive capacity, no absent/inactive/resting employees;
- employee -> employee/time slot: capacity 1, prevents overlapping work;
- employee/time -> rule/time: only authorized assignments during operating hours;
- rule/time -> sink: required simultaneous staff count.
Dinic's maximum flow gives exact maximum coverage for **fixed daily availability and rest choices**. Daily staff-slot deficit is explicit if full flow impossible. Primary and previous assignments are tried first deterministically; this is a traversal preference, not a globally optimal cost objective. Weekly off choices are made separately: fixed rest protected; flexible rest chooses lower primary workload within a Monday–Sunday week, with preferred day as tie-break. No guarantee of globally optimal monthly rest selection. A new day is solved when affected; unchanged days are preserved. Assignments within a repaired day may move, even if unrelated to the absence. A separate validator checks authorized and operating slots, absences, overlaps, capacity, fixed rest, complete-week rest and staff-shortfall. No invalid partial solution is marked publishable.

## Assumptions and limitations
- Scheduling window 09:00–17:00 Asia/Kolkata; 16 half-hour slots, productive time, no break modeling or overnight shifts. Capacity adjustable 1–16, reduced for sample leads.
- Coverage is defined as simultaneous staffing in fixed time windows, not a queue-volume forecast. Sunday minimum can override ordinary minimum; arbitrary weekday-specific overrides are not implemented beyond operating-day selection and Sunday override. A process has one operating window per day.
- An approved absence is full-day. Public holiday off is explicit per employee; brand closures are independent. Comp-off is an approved absence, not an earned-credit/expiry ledger.
- Weekly rest outside the selected month is computed deterministically but full cross-month published-roster continuity is not enforced. The independent validator checks complete weeks inside the month; partial weeks depend on computed calendar.
- Manual edits can create invalid draft allocations intentionally; publication is blocked until validation succeeds. Configuration changes can invalidate earlier published versions, whose historical status is retained but current conflicts are displayed; publication does not guarantee future changes won't invalidate coverage.
- Backup list ranks candidates by free matching slots then primary role; all eligibility and capacity constraints apply. A suggested individual is not a promise of full coverage. Solver may find a reassignment chain.
- No enterprise SSO, automatic notifications, leave accrual, ML, historical risk forecasting, or external integrations. No actual employee information should be entered in the demo.
- Shared public hosting availability depends on platform access settings. Local testing uses the same engine and schema via node:sqlite D1 adapter.

## Testing
Run npm test (Node test runner). Tests cover dataset invariants, baseline full-coverage month, calendars, leap year, overlap, leave conflict, incremental repair preservation, infeasibility, backup eligibility, capacity and multi-staff, plus actual API/SQL persistence, publication guard, session isolation and CRUD. npm run validate checks Worker artifact syntax/export. Browser QA and hosted smoke-test evidence are reported separately.
 
## Answers to the assessment's eight questions
1. **Entity modeling:** normalized master records scoped to a workspace and linked by composite foreign keys; rules link brands to processes, assignments link employees to rules, with primary and backup roles. Pod leads belong to pods. Roster days are versioned.
2. **Generation:** compute operating demand and weekly rest; solve per-date integral max flow subject to capacity and eligibility. Validate separately before allowing publication. Missing flow is an explicit shortage.
3. **Single/multi:** one primary covers every process for a dedicated brand, multiple primaries share separate or overlapping processes, and backups are authorized independently.
4. **Dedicated employee unavailable:** simulate removing their allocations, identify all affected rules and slots, rank available authorized backups, then repair that date and show residual gaps.
5. **Conflicting requirements:** preserve hard employee constraints and maximize feasible covered slots; report uncovered demand rather than assigning nonexistent or double-booked workers.
6. **Automation vs human:** automate allocation, validation, backup eligibility and repair; managers configure rules, approve leave and explicitly publish. Human review remains necessary for operational tradeoffs.
7. **2x scale:** index and paginate large assignment lists, cache date eligibility, use sparse flow edges, schedule in asynchronous jobs, partition independent pods only if there are no cross-pod dependencies, and benchmark.
8. **Another week:** add global weekly-rest and preference optimization, arbitrary day overrides, snapshot configuration versions, robust identity/RBAC, comp-off ledger, broader test coverage and load tests.

## Approach note
RosterIQ converts brand-process coverage into an integral staffing flow problem that allocates authorized resources without overlapping assignments or exceeding capacity. An independent validator blocks publication of incomplete rosters, while leave simulation and incremental repair help operations managers understand and respond to changes. A relational database stores configurable business rules and versioned monthly rosters.

## Version 2 — role-based authentication and privacy

The public website is a fictional demonstration. The old anonymous workspace API is retired. Existing anonymous workspaces remain in the database but are not exposed by the authenticated API; creation of a fresh authenticated workspace seeds the same 36 employees and 25 brands and an initially published January 2027 roster.

### Demo login
Select Admin, HR, or Employee on the sign-in screen and press Sign in. The preset public credential is accepted **only without a workspace code**, to create a new isolated demo. A private random password and workspace code are displayed once after creation. Save them, then use them for future sign-ins. The other two seeded role accounts receive random undisclosed passwords; the Admin can reset HR/Employee account passwords or create new accounts and share the workspace code and private credentials with authorized colleagues. This avoids using public demo passwords as access credentials for existing workspaces.

- Admin: workforce management, roster generation, repair, publication, requests, account creation/activation/deactivation/password reset, audit log.
- HR: workforce management and leave approvals, roster generation, repair and publishing; no account management or audit log.
- Employee: only their own published roster and their own requests. Request an absence; HR or Admin reviews it, and approval creates a repaired draft if a roster exists. Managers must review and publish that draft. A pending request does not change coverage.
- All roles: change own password, logout, eight-hour sessions. Password change, reset or account deactivation revokes affected sessions.

### Security design and limitations
Server-side authentication and role checks protect every API. Employee identity is derived from the authenticated account rather than a submitted employee identifier. Passwords are uniquely salted and hashed using Web Crypto PBKDF2-SHA256 (100,000 iterations for Worker compatibility). Session identifiers are random 256-bit values, stored only as SHA-256 hashes, returned in HttpOnly, SameSite=Strict cookies with Secure on HTTPS, and expire after eight hours. Login failures are throttled per workspace/email, and demo creation per originating IP. Cross-origin writes are refused. Audit records capture sign-in, sign-out, account and leave operations, and attempted scheduling mutations, without passwords. No third-party identity service or real employee information is used.

This is an assessment demo, not production-certified security. OWASP recommends stronger password hashing parameters for production (e.g. Argon2id; see https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html). Add enterprise SSO/MFA, email recovery, an external security review, account recovery for admin, retention and rate-limit cleanup, and transactional concurrency review before real staff data is introduced. The site remains public to enable recruiters to create their own demos. Do not enter real personal data. Employee shift swaps, notification delivery, self-service email password reset, and two-factor authentication have not been implemented.

### Verification
The test suite now adds an end-to-end RBAC integration test: unauthenticated denial, employee manager-route denial, HR account/audit denial, rejecting public demo credentials for existing workspaces, employee identity scoping, approval/repair and publish, logout, deactivation and password-change session revocation. Use `npm test` and the same local setup as version 1; migration 0001 is applied automatically by the local adapter on existing databases.
