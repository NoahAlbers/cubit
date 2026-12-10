# Cubit pre-launch checklist

Last reviewed: **2026-12-10**. **Not cleared for operational launch.**

This is the release gate for replacing the existing membership system, not a
feature wish list. The review VPS must keep live doors, PayPal imports and email
delivery disabled while these gates remain open. Tests use isolated synthetic
data; operational records and credentials never belong in this file.

Update this checklist in the commit that changes a gate. A checked item needs
evidence, the tested release, and a named reviewer. Passing CI or deploying to
review alone does not approve launch. Owners marked **Unassigned** must be named
by the makerspace; target dates and sign-off dates must not be invented.

The [read-only parallel-run plan](deploy/PARALLEL-RUN-PLAN.md) keeps Tonic operational.
The mirror feed is enabled. Normal staff screens support read-only Tonic data; the
old editable member-data copy is retired after a recovery checkpoint. This does not waive any cutover or integration gate below.

## Dedicated production VPS

The deployment target is Cubit's existing dedicated VPS. The second VPS holds
off-server backups and the independent audit store. Tonic and WordPress stay on
their current droplet. The dedicated VPS currently serves read-only parallel
review and the separate synthetic demo.

1. **Rehearse the release in parallel review.** Verify off-server backup and
   isolated restore, run CI on the exact candidate, and check both workspaces
   over HTTPS after activation. Confirm the next scheduled Tonic snapshot appears.
2. **Prepare a separate operational database and runtime configuration.**
   The current application accepts local, hosted-review and hosted-demo settings.
   Build and test an explicit operational mode with its own database grants,
   credentials, migrations, backup coverage and network policy. Preserve the mirror
   as the comparison source during the rehearsal.
3. **Prove the integrations in isolation.** Reconcile a final import against
   Tonic, test PayPal event handling in sandbox and have the door maintainer test
   Cubit's decisions on spare hardware. Record the authoritative system and the
   rollback steps for each writer.
4. **Approve cutover.** Complete the account, domain, recovery, monitoring and
   staff acceptance gates below. Record the tested revision, restore point, named
   operators and cutover window before directing live activity to Cubit.

On December 10 the review and demo services recovered after a MySQL maintenance
stop. Their installed service definitions now start both workspaces when MySQL
starts. A vault prune had left encrypted objects unreadable by the backup receiver.
The affected files were repaired and the vault maintenance code updated. Independent
backup-failure alerting and a replacement-host recovery rehearsal remain open.

Codex verified the December 10 release rehearsal on the dedicated VPS. Snapshot
`13f3c171cc12` restored from the backup server into an isolated MySQL instance
in under four minutes. The review, synthetic demo and parallel schemas, waiver
files and checksums passed. After clearing stale locks left by exited local
processes, a subsequent backup completed both locally and off-server. Inventory
then showed seven local and 54 remote snapshots. The 02:15 Eastern schedule was
enabled. Release `2058b4d` passed [GitHub CI](https://github.com/NoahAlbers/cubit/actions/runs/48617576870)
and activated in parallel review. The public HTTPS page and its JavaScript assets
returned 200. The review service required the mirror and the demo used synthetic
data. The next scheduled Tonic snapshot, captured at 13:45 Eastern, published at
13:46 Eastern after activation. Operational credential rotation and mandatory
staff MFA remain open.

## Verified foundations

- [x] Integrate normal staff screens with pinned snapshots; reject parallel business
  mutations; preserve source status/balance and label projections.
- [ ] Complete staff acceptance testing against the same Tonic snapshot, including
  canceled, overdue and credit cases and key ownership searches. Owner: Unassigned.

On 2026-09-28, Codex deployed `2c1d132` after [GitHub CI 36420790584](https://github.com/NoahAlbers/cubit/actions/runs/36420790584) passed. The fresh off-server recovery checkpoint restored successfully into an isolated database, including waiver files and checksums. A final SQL recovery archive was retained root-only on both hosts before retiring the disposable review business records. All four staff identities and credential fingerprints were preserved, along with operational settings and audit history. Mandatory parallel mode is enabled; the old editable workspace cannot be selected. The deployed adapter matched every source member's identity, status and stored balance, all six dataset counts and the payment total. Every enabled and disabled key found its owner through member search. Three explicitly provisioned administrator accounts passed normal HTTPS sign-in, organization access and snapshot access after retirement. Recovery configuration was refreshed on the backup host. These checks do not establish physical door enforcement or approve operational cutover; historic billing projections remain estimates.

On 2026-09-25, Codex deployed `0d8093f` after [GitHub CI 36182116117](https://github.com/NoahAlbers/cubit/actions/runs/36182116117) passed. A manual and a scheduled source snapshot published successfully; the next source run was scheduled 15 minutes later. Export/delivery took approximately 3–4 seconds. An exact replay was rejected as a duplicate without adding records. Source service start times and restart counts were unchanged. The source account has column-level SELECT only and password-column access was denied. Cubit's mirror reader has SELECT only; isolated tests rejected business writes, stale/conflicting links, demo access, malformed snapshots and interrupted imports. Desktop/mobile synthetic UI checks and the deployed reader passed. The backup VPS independently restored all three databases, including mirror counts/payment totals/table integrity, with no working database replaced. Recovery configuration was refreshed in the authorized root-only archive. Existing staff MFA was not bypassed for browser verification.

- [ ] Observe at least a full day of scheduled snapshots, including Tonic's nightly
  payment import; investigate failures and reconciliation differences. Owner: Unassigned.
- [ ] Complete the longer billing/access comparison period and controller inventory
  in the parallel-run plan before any operational cutover. Owner: Unassigned.
- [ ] Build and validate a PayPal export/import workflow for subscription identifiers
  and membership matching. Manual subscription linking has been removed. Email-only
  matches are not sufficient; subscription cancellation processing remains disabled.
  Owner: Unassigned.

On 2026-09-25, Codex deployed `f7300c3` after [GitHub CI 36163957957](https://github.com/NoahAlbers/cubit/actions/runs/36163957957) passed. Trusted-browser metadata, private successful-sign-in history, organization time zone/currency, administrator backup-failure reviews, and retained health charts passed isolated database/browser tests and desktop/mobile layout checks. Fresh and existing schemas matched the entities. Both hosted workspaces applied migrations 14–19 after backups; HTTPS, the administrator MFA challenge, services and backup-worker heartbeat passed. Review health samples were confirmed in storage; demo sample storage remained empty. Eastern Time (`America/New_York`) and USD remain the defaults. Approximate sign-in location still requires an operator-maintained local City MMDB file. Real administrator pages were not accessed by bypassing MFA; their interaction checks used the local/isolated workspaces. These results do not close the operational gates below.

On 2026-09-25, Codex verified the MFA-only sign-in screen and optional 30-day browser trust using an isolated database and browser: passwords remain required, tokens are hashed, expiry is absolute, fresh MFA is required for issuance, and forgetting computers ends all sessions. Fresh/existing-schema migration checks passed; local migration 13 followed a database backup. Report view toggles were checked for stable scroll and zero report refetches. Staff-only system diagnostics and demo isolation passed. These checks do not replace the operational policy and independent-review gates below.

Security follow-up verified by Codex on 2026-09-25 with isolated database/browser regressions, frontend tests, builds, and fresh/existing-schema migration checks: Administration-only backup settings/pruning; account-ID upload quotas and persistent upload limits; demo-waiver compliance isolation; link-only password assignment and reasons for staff email corrections; persistent escalating MFA cooldowns; bounded member-directory access; and malformed portal-input handling. Mandatory staff MFA and protected off-server recovery remain launch gates. Release `bbf54e0` passed [GitHub CI 36133890423](https://github.com/NoahAlbers/cubit/actions/runs/36133890423) and was deployed to review by Codex on 2026-09-25. Both review and demo applied migration 12 with no schema drift; local migration also completed after a backup. HTTPS, service health, the administrator MFA challenge, and synthetic-demo API checks passed. Authenticated review-page verification was limited by the administrator’s enrolled authenticator; no MFA code was attempted or bypassed.


- [x] Patch backend dependencies, remove unused vulnerable packages, add weekly
  dependency updates and CI production audits. Evidence: `ac65a7d`; review verified.
- [x] Harden headers, login timing/limiting and legacy member writes; remove unused
  legacy routes. Evidence: `5e4035f`; review verified. `/ACON` and `/paypal` stay blocked.
- [x] Align local, CI and review application runtime on Node 22 and MySQL 8.4;
  local database migration backed up and table counts checked. Evidence: `1f12083`.
  The configured recovery image was also inspected on 2026-09-24: MySQL 8.4.11,
  digest `sha256:0744ee5ef89ce6ccfa13de3e579fe6b9e27f93dd70da9c06d2c908b1b193fb8d`.
- [x] Revoke sessions on password, role, login-email and sign-out changes; reject
  weak newly assigned passwords. Evidence: `fb25a74`, isolated database regressions.
- [x] Implement and test single-use 24-hour invite/reset links, encrypted TOTP,
  single-use recovery codes, email-change audit/notices and whitespace cleanup.
  Evidence: `1cb6004`, CI run `36024152683`, review deployed and `/health` verified.
  Manual links do not prove email ownership or complete staff enrollment.
- [x] Upgrade the frontend to Angular 22 with production builds and Vitest in CI.
  Full screen/workflow acceptance and the end-to-end CI layer remain below.
- [x] Implement Administration, Staff User and Member permission boundaries and
  organization/staff management. Codex verified on 2026-09-24 with isolated
  database regressions, production builds and component tests: stale updates,
  duplicate addresses, self-demotion protection, session revocation and legacy-API
  permission bypass attempts. This does not replace the operational staff-account
  review or independent authorization review below.

These are implementation checks, not independent security or operational approval.

Staff-workflow follow-up verified by Codex on 2026-09-24: compact profile totals,
member-specific waiver records, key status styling, guided plan changes, reversible
grace rules, organization/staff permissions, separate portal navigation and combined
staff security/settings. Local verification passed 19 frontend tests, the isolated
database/browser suite, fresh/existing-schema migration checks, responsive login
checks, lint/format checks and 11 backup-worker tests. Full dependency audits found
no known vulnerabilities. These results do not clear the launch gates below.

Follow-up release `b437c04` adds bounded/paginated notes, profile and sidebar
layout refinements, separate plan-ending controls, authenticator QR/manual-key
setup and grouped staff alert preferences. Codex verified desktop and mobile
layouts, 21 frontend tests, backend checks, isolated database/browser workflows,
and fresh/existing-schema migrations on 2026-09-24. Email-reset requests remain
disabled and issue no token; alert previews send or queue nothing. Provider
connection and live event delivery remain open launch gates.
GitHub CI `36054880737` passed. Codex verified the deployed release on 2026-09-24:
review and synthetic-demo each have 11 migrations with zero schema drift,
both application services and Caddy are active, and trusted HTTPS `/health`
returns 200. This is review verification, not authorization for live cutover.

## 1. Accounts and access

Owner: **Unassigned — account administrator**. Target: **Unassigned**. Sign-off: **Pending**.

- [ ] Reconcile duplicate normalized login emails without silently merging member,
  payment or waiver history. Install and test a unique normalized-email constraint.
  Ambiguous logins currently fail closed; staff must decide the correct identities.
- [ ] Review the administrator list, assign individual staff credentials and verify
  invite/reset identity checks. Record who can grant or revoke staff access.
- [ ] Enroll every operational administrator in TOTP; have each person store their
  recovery codes privately. Enable mandatory staff MFA only after enrollment and
  test recovery without bypassing an enrolled second factor.
- [ ] Store the MFA encryption key outside the VPS, assign its custodian, and prove
  the restored key decrypts enrolled accounts on an isolated recovery server.
- [ ] Configure and test explicitly authorized email transport for invite/reset
  delivery and login-email confirmation. Verify delivery, expiry, resend limits,
  failures and address ownership. Until then staff share links manually and
  email changes generate staff notices; no automatic emails are sent.
  Staff settings now includes a disabled email-self reset control and locally
  generated authenticator QR/manual-key setup. Provider connection remains a
  deliberate later step; saved alert choices cannot enable delivery by themselves.
- [ ] Review every test/imported login before operational access. The generated
  portal test login stays enabled on **review** by explicit owner request; that
  is not approval to carry it into production. Keep synthetic demo data isolated.
- [ ] Rotate the shared review administrator credential before operational use
  through the separately managed credential process. Never commit credentials.

## 2. Backups and recovery

Owner: **Unassigned — server/backup operator**. Target: **Unassigned**. Sign-off: **Pending**.

Latest local evidence: on 2026-09-24, review release `0c58159` created v2 snapshot
`c2dff18856f1` and successfully restored it into an isolated database, checking
both databases, waiver files and checksums. The deployed inventory shows retained
copies, creation times and captured sizes. CI run `36029780195` passed; Codex
verified the deployed result. This is **not** an off-server or fresh-VPS rehearsal.

- [x] Connect a private off-server destination and configure its schedules/retention.
  On 2026-09-25, the owner-supplied dedicated backup VPS received encrypted copies.
  Review retains its daily 02:15 Eastern schedule; remote retention is at least
  30 days from receiver observation, with a weekly independent recovery test.
- [x] Enforce append-only off-server storage under separate administrative control.
  Verified actual snapshot DELETE and overwrite attempts from the CRM were denied,
  and the snapshot bytes were unchanged. All remote DELETE/PUT/PATCH requests are
  blocked; temporary restic locks stay on the CRM. Its IPs cannot use backup-server
  SSH. Remote pruning belongs only to the backup operator and preserves the last
  independently verified recovery point. See [vault operations](deploy/vault/README.md).
- [x] Remove private service configuration from new ordinary backup payloads.
  Evidence: release `0c58159`, `cubit-backup-v2` capture regression, 11 worker tests passing,
  reviewed by Codex on 2026-09-24. Previous v1 snapshots remain sensitive and
  restorable; their retention and independent secret custody need operator review.
- [ ] Put the restic repository password and any configuration-decryption key in
  independent secure custody. Record named primary and fallback custodians privately.
  With explicit owner approval, a root-only service-configuration archive and the
  matching restic key are now on the backup VPS. The directory is 0700 and files
  are 0600. Name the custodians and put the operator credentials/recovery key in
  an organization-controlled password manager before launch.
- [x] Verify the configured recovery image's immutable digest and actual MySQL version.
  MySQL 8.4.11 was confirmed from the pinned image. Both database schemas, uploaded
  waiver BLOBs, retained DocuSeal files and checksums passed isolated restoration
  from off-server copies on 2026-09-25. Full application recovery remains below.
- [ ] Rehearse a full restore **from off-server storage onto a fresh server**. Verify
  logins, member/billing totals, retained documents, permissions and integration
  isolation. Record snapshot ID, release, elapsed recovery time and acceptable data
  loss. Built-in container restoration alone does not satisfy this gate.
- [ ] Confirm schedules, retained copies and failure visibility on the deployed
  release. Test interrupted jobs, unavailable storage and a nearly full disk without
  deleting the last usable recovery point. See [operations procedure](deploy/BACKUPS.md).
  Review evidence: `4a48393`, [CI 36169583867](https://github.com/NoahAlbers/cubit/actions/runs/36169583867),
  schema migration 20 in both workspaces, five remote snapshots, successful fresh
  backup and off-server recovery jobs. The independent backup-server restore of
  snapshot `f0d91f0709ba` and the populated audit-chain check passed at 18:03 UTC.
  All existing review audit events were archived
  with zero pending records/conflicts. A simulated delivery outage retained its event
  and retry delivered it without loss; the deployed application read the remote
  archive. Synthetic demo and administrator MFA isolation passed. Unit tests cover
  low-storage rejection, immutable audit records, scoped credentials, retry-before-
  cleanup and receipt-based retention. Operational near-full-disk/failure drills,
  named monitoring owners and final schedule approval remain required.

## 3. Waivers and DocuSeal

Owner: **Unassigned — waiver administrator and server operator**. Target: **Unassigned**. Sign-off: **Pending**.

- [ ] Restrict the public DocuSeal proxy to necessary signing/file/assets paths;
  verify its admin sign-in returns 404 externally or is behind an approved allowlist.
  Prove actual member signing and downloads still work through that restriction.
  Boundary deployed with `0c58159`: external `/sign_in` returned 404, admin/API
  paths were blocked, and an existing signing page plus eight assets loaded
  through trusted HTTPS. Codex verified on 2026-09-24. A complete designated
  signing/download walkthrough still needs the waiver administrator.
- [ ] Give the DocuSeal administrator an individual strong password and MFA; store
  recovery credentials privately. Keep its API/database ports private.
- [ ] Have the makerspace approve the actual waiver document, required signer
  fields, version rules, retention and paper-upload review process.
- [ ] Complete a clearly designated test signing and staff/member upload/download
  walkthrough. Check another member cannot retrieve the document, template changes
  preserve old signatures, and completed PDFs/certificates survive backup restoration.
  Removing Cubit's extra preview password does not complete these launch checks.

## 4. Database, dependencies and application verification

Owner: **Unassigned — technical release owner**. Target: **Unassigned**. Sign-off: **Pending**.

- [x] Replace startup schema changes and synchronization with versioned migrations
  run by the deployment operator. Build a fresh database using only migrations and
  compare it with the review schema; enforce entity/migration drift checks in CI.
  Implementation: `1ef26ce`, CI `36037444971`. Frozen baseline and versioned
  transitions are wired into deployment and explicit local setup; startup performs
  no DDL or seeding. Fresh and existing-schema tests preserve fixture IDs/money and
  detect drift. Local copied data was backed up and migrated on 2026-09-24; app
  privileges were reduced to CRUD. Codex verified hosted release `e87e500` on
  2026-09-24: nine migrations in each database, zero schema drift, CRUD-only app
  grants, three active services and trusted HTTPS health.
- [x] Complete the specified major backend upgrades in separate reviewed pull
  requests: TypeORM 1.x, Express 5.x, compatible current TypeScript, dotenv and
  reflect-metadata. Do not merge dependency branches solely because one check is green.
  Separate PRs #13–#20 cover the backend majors, compatible TypeScript 6, frontend
  libraries/tests and pinned current GitHub Actions. See [dependency maintenance](DEPENDENCIES.md)
  for current versions and upstream compatibility limits. Combined PR #21 passed
  CI `36040603185`; release `e87e500` was deployed and verified by Codex on
  2026-09-24. Full development/runtime audits reported zero known vulnerabilities.
- [x] Add typed request validation throughout operations, staff tools, waivers and
  backups. Enforce linting/formatting in CI and resolve material findings.
  Evidence: `c546c8d`, PR #22, CI `36043351177`; deployed as `a7f7666` and verified
  by Codex on 2026-09-24. Invalid-body/no-mutation tests, valid waiver operations,
  full backend/browser/database checks and lint/format checks passed. Clean builds
  remove retired compiled entities; TypeORM's explicit drift CLI passes. The
  deployment reran zero migrations and both hosted schemas matched the entities.
- [x] Cover login, member directory/profile and portal with frontend smoke tests;
  run isolated end-to-end verification in CI. Evidence: `922b25f`, CI run
  `36034566869`, deployed to review on 2026-09-24. Codex verified 14 component
  tests, login at 320–2560px, and a browser → API → disposable MySQL walkthrough.
  Profile draft/save behavior and copy-control containment at 390px and 1280px
  also passed. Trusted HTTPS health and all three hosted services were verified.
  This does not replace staff acceptance below.
- [ ] Walk every sidebar and portal screen on the review VPS, including saves,
  cancellation, keyboard/mobile use and errors. Record staff acceptance separately
  from the automated synthetic checks.
- [ ] Run the full backend/database/frontend/backup suite and production dependency
  audits against the release candidate. Resolve high/critical runtime findings;
  document any accepted lower-severity findings with an owner and review date.
- [ ] Rehearse deployment failure and code rollback; document when database restore
  is required instead. Back up immediately before operational schema/data changes.

## 5. Doors, payments and imported records

Owner: **Unassigned — door maintainer, payment administrator and membership officer**.
Target: **Unassigned**. Sign-off: **Pending**.

- [ ] Agree on and implement an authenticated per-device door protocol (mTLS or
  HMAC with per-device keys, timestamps and replay protection). Return only
  allow/deny; protect and rate-limit any fob-list endpoint. Keep legacy `/ACON`
  blocked until the replacement is tested with the actual door maintainers.
- [ ] **Prove membership revocation at every physical door before launch.** Entry
  requires an Active membership AND an enabled assigned key; staff blocks always
  deny entry. Test Inactive, Canceled, no current plan, grace expiry, disabled key,
  and future/current final billing dates using an actual card at every controller.
  Record the maximum revocation delay and a controller acknowledgment/version.
- [ ] Define and implement expiration for cached door permissions. A stale/offline
  allowlist must not grant indefinite access. Test disconnection, reconnect,
  controller restart and clock drift; agree on a bounded expiry and staff-assisted
  fallback with the door maintainers. Never affect emergency egress.
- [ ] Test payment/grace restoration without clearing staff blocks or individually
  disabled keys. An enabled key in Cubit is not evidence that a physical door has
  received a change. Keep review disconnected and use the current system for
  urgent access revocation until cutover is approved.
- [ ] Test valid, unknown, refused, replayed, offline and revoked-device cases;
  agree on door fail-safe behavior and a staffed rollback procedure before cutover.
- [ ] Implement verified PayPal webhook signatures, expected currency and payment
  idempotency. Exercise duplicate, delayed, reversed and unknown-payer events in
  sandbox; unknown payers must enter matching rather than silently create members.
- [ ] Have staff reconcile imported balances and identity collisions. Approve final
  billing dates, corrections/write-offs and grace/access policy, recording reasons.
  Historical unpaid totals must not automatically determine operational access.
- [ ] Agree on a final export/cutover window, reconciliation totals and rollback
  boundary. Test the final import without contacting or changing the existing
  production server during review development. Avoid double-posted payments.
- [ ] If access-alert emails ship at launch, explicitly enable approved recipients
  and transport after testing durable 15-minute duplicate suppression, retries and
  no emails for successful entries. Otherwise record that alerts remain disabled;
  do not replay historical scans into email delivery.
- [ ] Before enabling any broader staff alerts, verify each selected event source,
  recipient role and opt-in, quiet-hour/time-zone behavior, duplicate suppression,
  retries and unsubscribe behavior. The grouped preferences and fictional preview
  are implemented; payment/controller/monitoring sources and an email worker are
  not. Never treat a saved checkbox as evidence that delivery is operational.

- [ ] Approve the 30-day trusted-browser MFA policy and staff guidance for shared computers.
  Passwords remain required. Verify expiry, revoked browsers, credential changes and
  forget-all recovery against the release candidate; keep recovery codes private.
- [ ] Confirm the 10-minute inactivity prompt and two-minute automatic browser sign-out
  policy with staff. Exercise unsaved edits, multiple tabs, refreshes, device sleep and
  offline use on supported browsers. Local unit and browser checks cover timing,
  renewal, draft preservation, expiry and protected-page removal. This clears browser
  sessions; server token expiry/revocation and explicit all-device sign-out are separate.

## 6. Hosting, privacy and operational sign-off

Owner: **Unassigned — deployment operator and makerspace launch approver**.
Target: **Unassigned**. Sign-off: **Pending**.

- [ ] Confirm the exact operational hostname and DNS ownership. Prior discussion
  includes both `.org` and `.com`; do not guess. Retain the existing VPS hostname
  for review. Verify trusted HTTPS, HTTP redirect, HSTS and renewal on the final host.
- [ ] Review firewall rules, private MySQL/DocuSeal bindings, service permissions,
  OS patching and SSH recovery. Keep copied data and demo databases/credentials apart.
- [ ] Arrange rotation of previously exposed operational credentials with their
  owners before launch. Existing production credential changes are outside this
  repository task and must be coordinated without interrupting the makerspace.
- [ ] Before making the repository public, review **all Git history** for sensitive
  material, remediate history using an approved plan, and verify a fresh clone.
  Keep it private until that review is signed off. History rewriting is a separately
  reviewed operation; removing a file from the latest commit is insufficient.
- [ ] Obtain an independent review of authentication, authorization, member portal,
  upload/download handling, door and payment integration. Run an authorized security
  scan against the release candidate with safe test data; fix and retest findings.
- [ ] Verify recovery from a Git revision with a compatible database backup.
  Successful VPS updates now keep only the current code release; immediate rollback
  remains available during activation, but later rollback requires rebuilding code.
- [ ] Configure independent health, disk-space and backup-failure monitoring.
  The Settings & Automation health panel provides cached read-only diagnostics,
  not out-of-band monitoring or alert delivery. The demo hides real VPS readings.
  Five-minute samples (seven days) and hourly summaries (90 days) now provide
  diagnosis history; missing samples and failures between samples still require
  independent monitoring. Verify sample collection and retention after deployment.
  Charts now use recorded coverage, capacity percentages and availability bars.
  Saved off-server backups groups remote inventory, audit delivery, recovery tests,
  disk space and RAM, with stale-reading and failed-copy warnings. Confirm these
  warnings during a controlled outage before launch; CRM access remains append-only.
  Test alert delivery and acknowledgment. Name the on-call person and backup contact,
  with an incident/restore runbook accessible if this VPS is unavailable.
- [ ] Record final acceptance: release SHA, backup snapshot, recovery evidence,
  staff training/handover, named reviewers and dates. The makerspace launch approver
  explicitly authorizes cutover. Until then Cubit remains a separate review system.

## Sign-off record

| Gate | Named owner | Target date | Evidence / tested release | Reviewer and signed-off date |
| --- | --- | --- | --- | --- |
| Accounts | Unassigned | Unassigned | Pending | Pending |
| Off-server backup and full recovery | Unassigned | Unassigned | Pending | Pending |
| Waivers / DocuSeal | Unassigned | Unassigned | Pending | Pending |
| Migrations / application acceptance | Unassigned | Unassigned | Pending | Pending |
| Doors / PayPal / reconciliation | Unassigned | Unassigned | Pending | Pending |
| Hosting / independent review / on-call | Unassigned | Unassigned | Pending | Pending |
| Final cutover authorization | Unassigned | Unassigned | Pending | Pending |

Optional features such as photos, extra reports and broader member lifecycle work
do not block launch unless the makerspace explicitly adds them to these gates.
Separate staff identities remain planned; individual operational staff credentials,
permissions and MFA are mandatory even while logins share the member-record model.

- [ ] Review login-history privacy and retention with the organization; configure and maintain a local City MMDB file if approximate login locations are wanted. Confirm reverse-proxy IP attribution before launch.

- [ ] Confirm the organization time zone and ledger currency before operational import; currency selection changes labels only, not exchange rates. Validate provider currency matching before enabling any live payment imports.
