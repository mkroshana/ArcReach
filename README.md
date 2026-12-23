# ArcReach

**ArcReach** is an internal cold email outreach and campaign automation platform built with Next.js 15, React 19, PostgreSQL, and Prisma.

---

## Technology Stack

- **Core Framework**: [Next.js 15.5](https://nextjs.org) (`15.5.26`, App Router), React 19 (`19.2.1`), TypeScript 5.9 (`5.9.3`)
- **Database and ORM**: PostgreSQL 16 managed with [Prisma 6.19](https://prisma.io) (`6.19.3`, see [schema.prisma](schema.prisma))
- **Email Delivery and Sync**: Azure Communication Services (`@azure/communication-email` 1.1) as the sole outbound send provider; inbound replies are read over IMAP
- **UI and Styling**: Shared primitives in [components/ui](components/ui), Tailwind CSS 4.1 (`4.1.11`, configured in [app/globals.css](app/globals.css) and [postcss.config.mjs](postcss.config.mjs)), and MUI (`@mui/material` for dialog shells, menus, tooltips, and theme tokens)
- **Motion and Charts**: Motion 12 (`motion/react`), [Recharts 3.8](https://recharts.org), and [Lucide React](https://lucide.dev)
- **Authentication**: Signed session JWTs via `jose` 6.2
- **Testing**: [Vitest 4.1](https://vitest.dev) (`4.1.8`)

---

## Core Features and Modules

1. **Campaign Analytics Dashboard** ([app/page.tsx](app/page.tsx))
   - Emails Sent, Open Rate, Click Rate, and Replies over the last 7, 30, or 90 days with deltas against the prior period, plus Failed Sends, Bounced, and Unsubscribed counts.
   - An Engagement Trends chart (daily emails sent, unique opens, and unique clicks), Conversion Funnel, Recent Campaigns table, Busiest Send Day breakdown, and Lead Sentiment summary.
   - Outbox health status (`Running`, `Stalled`, `Failing`, `Not Running`, or `Sending Disabled`) in the application shell, derived from the send worker lease heartbeat and Azure delivery settings.

2. **Campaign Sequences Builder** ([app/campaigns](app/campaigns))
   - Multi-step sequences with configurable wait delays (`waitDays`) in plain text or HTML, authored inline or loaded from a template.
   - Personalization variables (`{{firstName}}`, `{{name}}`, `{{company}}`, `{{jobTitle}}`, `{{email}}`) and Spintax (`{Hi|Hello}`).
   - Audience targeting (`Valid` or `Unverified` leads, or a lead group), `Skip Leads Emailed By` cross-campaign deduplication ([lib/campaignSkip.ts](lib/campaignSkip.ts)), campaign-timezone sending schedules, multi-mailbox sender pools, stop-on-reply, and open/click tracking toggles.
   - Campaign lifecycle covering `Draft`, `Active`, `Paused`, and `Stopped` ([lib/campaignStop.ts](lib/campaignStop.ts)). Only `Active` campaigns send, and only inside a complete saved sending schedule (days, start and end time, and timezone). Stopping an `Active` or `Paused` campaign locks edits and preserves every lead's current step and next send date until restarted. `Run Now` and `Send Step` queue due or step-waiting leads (after confirmation) for the background send worker rather than dispatching directly in the request.
   - Per-campaign Analytics tab ([components/CampaignAnalytics.tsx](components/CampaignAnalytics.tsx)) with per-step metrics, Lead Progress (separating mailable leads from `No Longer Mailable`), Timing panel, and Delivered or Engaged lead export to CSV or a lead group ([lib/campaignLeadExport.ts](lib/campaignLeadExport.ts)).

3. **Templates** ([app/templates](app/templates))
   - Reusable single-step and multi-step subject and body library with a variable toolbar, sample-lead preview, and HTML file import ([lib/templateImport.ts](lib/templateImport.ts)).

4. **Sender Accounts and Sending Limits** ([app/accounts](app/accounts))
   - Multiple sender mailboxes on verified Azure Communication Services domains. Outbound email always sends through ACS without SMTP credentials; optional `Reply-To` address and display name (`replyTo`, `replyToName`) and optional IMAP credentials allow reply collection.
   - Per-mailbox delivery and engagement telemetry (sent, delivered, unique opens and clicks, replies, hard bounces, and latest IMAP sync status or error).
   - Recipient domain and mail provider routing ([lib/senderRouting.ts](lib/senderRouting.ts), [lib/mailProvider.ts](lib/mailProvider.ts)): a mailbox (globally or within a campaign pool) can restrict sends to listed domains (such as `gmail.com`) or MX-resolved providers (`Google`, `Microsoft`, `Yahoo`), while at least one unrestricted mailbox handles all other domains.
   - Warmup volume ramp (`warmupLimit` + `warmupRamp` per active day), enforced by the send engine over a rolling 24-hour window. There is no external peer warmup network or simulated reputation score.
   - Global per-minute and per-hour rate limits set by an admin in Settings apply across all mailboxes together. When a global rate limit is active, all mailboxes share the resulting global 24-hour allowance ([lib/mailboxCapacity.ts](lib/mailboxCapacity.ts)) and only active warmup ramps cap individual mailboxes; when neither global limit is set, each mailbox's own rolling 24-hour `dailyLimit` applies.

5. **Lead CRM** ([app/leads](app/leads))
   - Paged lead directory with search, CRM status and validation filters, lead groups, multi-group membership cross-check, and Suppressed and Archived tabs.
   - CSV import with column mapping (optionally into a group), CSV export, and per-lead activity timelines of outbound dispatches and inbound replies.
   - `Check Domain MX` ([lib/domainCheck.ts](lib/domainCheck.ts)) inspects each lead's email domain via DNS MX records: non-existent domains and null MX records (RFC 7505) mark the lead `Invalid`, and transient lookup failures retry once after the batch before marking `Risky`. If no DNS server answers at all, the check aborts without mutating any lead. It does not probe SMTP servers and therefore cannot confirm individual mailbox existence. Running with no selection checks all `Unverified` and `Risky` leads after confirming the count and affected active campaigns.
   - Unsubscribed, hard-bounced, and `Invalid` addresses are written to the persistent suppression table (`SuppressedEmail` via [lib/suppression.ts](lib/suppression.ts)) and remain blocked across lead deletions and re-imports.

6. **Unified Inbox (Unibox)** ([app/unibox](app/unibox))
   - IMAP replies synced from configured mailboxes and grouped into threads by lead and subject with unread state tracking. Automated delivery status notifications, out-of-office notices, and auto-replies are classified and kept visible without pausing sequences or inflating reply counts.
   - Plain-text replies sent through ACS (blocked for unsubscribed addresses), sequence pause and resume controls, manual CRM lead status assignment (`Interested`, `Meeting Booked`, and others), search, and CSV export.

7. **Settings** ([app/settings](app/settings))
   - My Profile: display name, organization, and password updates.
   - Email Delivery (admins only): Azure Communication Services connection string (encrypted at rest with AES-256-GCM under `SECRETS_KEY`), verified sender domains, provider toggle (`AZURE` or `DISABLED`), and global per-minute and per-hour rate limits.

8. **Users Admin** ([app/admin/users](app/admin/users))
   - Admins create users, promote or demote roles, reset passwords, and disable, enable, or delete accounts. Disabling a user invalidates their sessions and pauses their active campaigns (`owner_disabled`); the last active admin cannot be demoted or deleted.
   - [middleware.ts](middleware.ts) redirects unauthenticated visitors to `/login` and non-admins away from `/admin`; API routes verify both session token version and current database role.

---

## How the Email Send Engine Works

The outbound send engine lives in [lib/sendEngine.ts](lib/sendEngine.ts). Server startup ([instrumentation.ts](instrumentation.ts)) invokes [lib/workerDaemon.ts](lib/workerDaemon.ts) **only when `SEND_WORKER_ENABLED=true`**. Without that variable set to `true`, the process never dispatches campaign mail or syncs IMAP replies (`Run Now` and `Send Step` still mark enrollments due in PostgreSQL, and the UI reports `Outbox Not Running` if no worker holds a fresh heartbeat). When multiple processes enable the flag, a database lease (`WorkerLease` in [lib/workerLease.ts](lib/workerLease.ts)) ensures only one process runs the send and IMAP loops at a time.

The lease holder runs the send tick every 30 seconds and the IMAP reply sync ([lib/imapService.ts](lib/imapService.ts)) every 3 minutes:

- **Interrupted-Send Reconciliation**: On startup and every 5 minutes, [lib/sendReconciler.ts](lib/sendReconciler.ts) inspects `EmailDispatch` rows stuck in `Sending` for more than 10 minutes and queries ACS by their stored `operationId`. Operations accepted by ACS become `Sent` and advance the enrollment; failed operations follow normal failure handling; unknown 404 operations under 24 hours old are deleted so the step retries; uncheckable rows older than 24 hours or lacking an `operationId` become `Unknown` (never resent, counted toward caps, excluded from `Sent` totals).
- **Eligibility, Schedules, and Claims**: Each send run auto-resumes expired engine pauses, pauses campaigns owned by disabled users, skips suppressed addresses and leads covered by `Skip Leads Emailed By` ([lib/campaignSkip.ts](lib/campaignSkip.ts)), enforces global rate limits ([lib/rateLimits.ts](lib/rateLimits.ts)) and campaign sending windows ([lib/sendSchedule.ts](lib/sendSchedule.ts)), reverts unscheduled active campaigns to `Draft`, and acquires an atomic per-enrollment claim ([lib/sendEligibility.ts](lib/sendEligibility.ts)).
- **Recipient Domain and MX Provider Routing**: [lib/senderRouting.ts](lib/senderRouting.ts) selects eligible sender mailboxes from the campaign pool by exact recipient domain first, then by MX-resolved mail provider (`Google`, `Microsoft`, `Yahoo` via [lib/mailProvider.ts](lib/mailProvider.ts) and [lib/mailProviderLookup.ts](lib/mailProviderLookup.ts), cached in `MailDomain` for 30 days), and finally open fallback mailboxes. Mailboxes still at their rolling 24-hour cap hold the lead until capacity frees up, and mailboxes that previously suffered a sender-side refusal (`EmailDispatch.senderRefusedAt`) for that lead are excluded.
- **ACS Dispatch and Quota Backoff**: Variables and Spintax are rendered ([lib/personalize.ts](lib/personalize.ts)), an `EmailDispatch` row is recorded in `Sending` state with a fresh `operationId` before calling Azure Communication Services ([lib/emailProvider.ts](lib/emailProvider.ts)), and the row transitions to `Sent` (`acceptedAt` stamped) only after ACS accepts it. There is no mock or stub send provider. When ACS rejects a send for quota or rate-limit exhaustion, the engine pauses the campaign for one hour (`pausedUntil`) and resumes it automatically afterward.
- **Signed Opt-Out and Suppression**: Campaign emails carry an HMAC-SHA256 signed token (`UNSUBSCRIBE_SECRET` in [lib/unsubscribeLink.ts](lib/unsubscribeLink.ts)) binding `leadId` and `dispatchId`, along with `List-Unsubscribe` and RFC 8058 `List-Unsubscribe-Post: List-Unsubscribe=One-Click` headers (plus an optional `mailto:` entry when `UNSUBSCRIBE_MAILTO` is set). In [app/api/unsubscribe/route.ts](app/api/unsubscribe/route.ts), `GET` renders a confirmation form without mutating state so link scanners cannot unsubscribe recipients, while `POST` (form submission or RFC 8058 one-click) writes the normalized address to `SuppressedEmail`, marks the lead `Unsubscribed`, pauses active enrollments, and records an `unsubscribe` event. Merged (`LeadAlias`) and deleted (`DeletedLead`) lead IDs still resolve so historical links remain functional.
- **Event Grid Delivery Webhooks**: [app/api/webhook/route.ts](app/api/webhook/route.ts) authenticates requests via constant-time comparison of the `X-ArcReach-Webhook-Secret` header against `WEBHOOK_SECRET`. Delivery reports (`Microsoft.Communication.EmailDeliveryReportReceived`) are applied by [lib/deliveryReport.ts](lib/deliveryReport.ts); ACS engagement events are acknowledged and ignored because ArcReach records opens and clicks exclusively from its own tracking routes.

---

## Dispatch Metrics and Duplicate Cleanup

Each outbound email writes an `EmailDispatch` row. To keep campaign metrics (`Total Sent Requests`, `Emails Sent`, `Delivered`, `Opens`, `Clicks`, and `Bounced`) accurate:

- A dispatch `status` is `Sending` (written before the ACS request), `Sent` (accepted by ACS), `Failed`, or `Unknown`. Only `Sent` rows count toward `Emails Sent`.
- Every sequence dispatch stores `stepOrder`, and the send engine enforces an idempotency guard preventing the same campaign step from being sent twice to the same lead.
- `deliveredAt` is stamped when an ACS delivery report arrives with status `Delivered`, and `deliveryStatus` records the latest ACS status (`Delivered`, `Expanded`, `Bounced`, `Suppressed`, `Quarantined`, `FilteredSpam`, or `Failed`). The `Delivered` metric counts dispatches whose `deliveryStatus` is `Delivered` without a bounce.
- Bounce classification ([lib/deliveryReport.ts](lib/deliveryReport.ts)): `Suppressed` is always `hard`. `Failed` is `hard` only when its reason indicates a bad recipient address (`5.1.x`, `user unknown`) and `soft` otherwise. `Bounced` is `soft` when the diagnostic indicates a temporary or sender-side refusal: `4xx` / `4.x.x`, `5.7.x`, mailbox full (`5.2.2`, `mailbox full`, `over quota`, `out of storage`), or spam, content filter, block list (`DNSBL`, `RBL`, `listed at`), reputation, policy, rate-limit, or authentication (`SPF`, `DKIM`, `DMARC`) wording, unless a `5.1.x` bad-address code is present. All other `Bounced` reports default to `hard`. Hard bounces stamp `bouncedAt` with `bounceType = 'hard'` and add the address to `SuppressedEmail`. Sender-side refusals stamp `senderRefusedAt` so the send engine retries the step from another allowed mailbox in the campaign pool.
- If any event in an Event Grid batch throws during processing, `/api/webhook` returns HTTP `500` so Event Grid retries the batch with backoff (`applyDeliveryReport` is idempotent); dispatches not belonging to ArcReach return HTTP `200` to avoid retry loops.

Under normal operation the send engine prevents duplicate step sends automatically. For historical rows created before `stepOrder` tracking, [scripts/audit-dispatches.ts](scripts/audit-dispatches.ts) provides an offline audit and cleanup utility (**read-only by default**):

- `--backfill` sets `stepOrder` on legacy rows only when the subject matches a single step and no other row for that lead already holds or infers that step.
- `--fix` removes extra `Sent` rows sharing the same `(campaignId, leadId, stepOrder)`, keeping the row with engagement events, else a delivery report, else a provider ID, else the earliest timestamp. Rows with events, `Failed` / `Sending` / `Unknown` rows, and rows with only an inferred step are never deleted.

```bash
# 1. Apply any schema changes first (stop any running local next dev server on Windows so Prisma binaries are unlocked):
npx prisma db push --schema schema.prisma

# 2. Dry run historical audit (read-only, makes no changes):
npx tsx scripts/audit-dispatches.ts

# 3. Backfill unambiguous stepOrder values and remove duplicate Sent rows:
npx tsx scripts/audit-dispatches.ts --backfill --fix
```

---

## Bot Filtering and Engagement Metric Accuracy

To prevent enterprise mail scanners (Proofpoint, Barracuda, Mimecast, Microsoft SafeLinks) and image proxies from inflating open and click rates:

- **Single Source of Truth**: Engagement events are recorded exclusively by the self-hosted tracking routes ([app/api/track/open](app/api/track/open) and [app/api/track/click](app/api/track/click)).
- **Machine Events Retained Separately**: Automated hits classified by [lib/botFilter.ts](lib/botFilter.ts) are stored as `machine_open` and `machine_click` with a `botReason`; user-facing open and click rates count only human `open` and `click` events.
- **User-Agent Classification**: Requests missing a `User-Agent` or matching known email security gateways, crawlers, link unfurlers (Slack, Teams, WhatsApp, Facebook, LinkedIn), headless browsers, or HTTP client libraries (`curl`, `python-requests`, Go, Java) are recorded as machine events.
- **Prefetch Window**: Opens and clicks arriving before `acceptedAt` or within 2 minutes of ACS accepting the send are classified as machine prefetches.
- **Link-Burst Detection**: Clicks hitting two distinct links of the same email within 2 seconds are classified as scanner link sweeps (`machine_click`).
- **Apple Mail Privacy Protection**: Bare `Mozilla/5.0` pixel fetches from Apple MPP proxies (which prefetch on delivery regardless of whether the recipient opens the message) are recorded as `machine_open`. Gmail and Yahoo image proxies fetch on user open and count normally.
- **No Implicit Opens and No HEAD Counting**: Clicks do not synthesize open events, and `HEAD` probes from link checkers are answered without recording engagement events.
- **Sent-URL Allowlist**: Click tracking redirects and records a click only when the target `url` matches a link actually sent in that `EmailDispatch` ([lib/emailTracking.ts](lib/emailTracking.ts)). When the dispatch row no longer exists (for example after a campaign history reset), nothing is recorded and redirects are permitted only to `PRE_RESET_LINK_DOMAINS` (`jobpromax.com`, `thejobhelpers.com`, `calendly.com`, and their subdomains); all other URLs render a neutral `Link Unavailable` page.

---

## Getting Started

### Prerequisites

- Node.js `^20.19.0` or `>=22.12.0` (matches `engines` in [package.json](package.json); CI and production run Node.js 22)
- PostgreSQL 16 (or compatible PostgreSQL instance)

### Setup Steps

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   Create a `.env` file in the repository root based on [.env.example](.env.example):
   ```env
   DATABASE_URL="postgresql://username:password@localhost:5432/arcreach?schema=public"
   APP_URL="http://localhost:3000"

   # Server-only secrets (generate each with: openssl rand -hex 32)
   SESSION_SECRET=""
   SECRETS_KEY=""
   WEBHOOK_SECRET=""
   UNSUBSCRIBE_SECRET=""

   # Keep "false" locally so `npm run dev` never dispatches campaign mail
   SEND_WORKER_ENABLED="false"
   ```

   #### Environment Variables

   - **`DATABASE_URL`**: PostgreSQL connection string (local PostgreSQL on port `5432`, or a hosted instance such as [Neon](https://neon.tech) or [Supabase](https://supabase.com)).
   - **`APP_URL`**: Public base URL without a trailing slash, used to construct open pixels, click redirects, and unsubscribe links. Use `http://localhost:3000` locally. In production (`NODE_ENV=production`), startup fails closed via [lib/productionEnv.ts](lib/productionEnv.ts) unless `APP_URL` is a non-localhost `https://` URL.
   - **`SESSION_SECRET`**: Signing key for session JWT cookies. Changing it invalidates active sessions.
   - **`SECRETS_KEY`**: AES-256-GCM encryption key (64 hex characters or at least 32 characters) protecting the stored ACS connection string and mailbox IMAP passwords. Keep it unchanged once set; set a unique key locally whenever connecting to a shared database.
   - **`WEBHOOK_SECRET`**: Shared secret validated against `X-ArcReach-Webhook-Secret` on `/api/webhook`. If empty or left at a placeholder/example value, `/api/webhook` rejects all requests.
   - **`UNSUBSCRIBE_SECRET`**: HMAC-SHA256 key signing unsubscribe tokens in outbound campaign emails. Keep it unchanged once set so links in previously sent emails continue to verify.
   - **`UNSUBSCRIBE_MAILTO`** *(optional)*: Email address appended alongside the `https://` URL in `List-Unsubscribe` headers for mail clients that only support `mailto:` opt-outs. ArcReach does not poll this address automatically.
   - **`SEND_WORKER_ENABLED`**: Set to `"true"` only on the production server to run the background send and IMAP sync worker. Keep `"false"` or unset in local `.env` files.
   - **`DOMAIN_CHECK_DNS_SERVERS`** *(optional)*: Comma-separated DNS resolver IPs (e.g. `1.1.1.1,8.8.8.8`) used by `Check Domain MX` and MX provider lookups on hosts where Node.js cannot read system resolvers.
   - **Generating secrets**: Run `openssl rand -hex 32` or `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`. When left empty in development, `SESSION_SECRET`, `SECRETS_KEY`, and `UNSUBSCRIBE_SECRET` fall back to dev-only constants in source; in production, the server refuses to start if any of those three is missing, shorter than 32 characters, or matches a placeholder or published value.

3. **Push the database schema:**
   ```bash
   npx prisma db push
   ```

4. **Seed the initial admin user:**
   Optionally set `ADMIN_EMAIL` (defaults to `admin@arcreach.com`) in `.env`, then run:
   ```bash
   npm run seed
   ```
   The script prompts for a password interactively (or reads `ADMIN_PASSWORD` from the environment); there is no default password. It creates an admin only when the database has zero admin users and never overwrites existing credentials. Manage passwords afterward via **Users Admin > Reset password** or **Settings**.

   For local development and integration testing, `npm run seed:dev` seeds the deterministic dev accounts (`admin-id-999` and `user-id-111`). It refuses to run when `NODE_ENV=production` or when `DATABASE_URL` points outside localhost/socket or a `*_test` database (override only with `npm run seed:dev -- --force`). `npm run dev` seeds the same dev accounts automatically under those local-only guards.

5. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000).

---

## Production Deployment (Proxmox LXC and GitHub Actions)

Production runs on a self-hosted Debian LXC container (**Proxmox LXC CT 211**, `jpm-mail`, migrated off Azure App Service and Azure Database for PostgreSQL) while keeping outbound email delivery and Event Grid delivery reports on Azure Communication Services.

### Runtime Architecture

- **Application Process**: Node.js 22 managed by `systemd` (`arcreach.service`), executing `npm run start` with runtime secrets stored outside the repository in `/etc/arcreach/arcreach.env` (`SEND_WORKER_ENABLED=true`).
- **Database**: Local PostgreSQL 16 bound to `localhost` inside the container, backed up via nightly `pg_dump` snapshots from the Proxmox host.
- **Reverse Proxy**: Traefik routes public HTTPS traffic to the container, separating interactive UI/login rate limits and CrowdSec protection from high-throughput public endpoints (`/api/track/*`, `/api/unsubscribe`, and `/api/webhook`) so mail-scanner bursts and Event Grid deliveries are not throttled.
- **Deploy Hook**: `arcreach-deploy-hook.service` listens locally behind Traefik at `/_hooks/deploy`, verifies HMAC-SHA256 webhook signatures within a 5-minute replay window for `refs/heads/azure`, and runs `/usr/local/bin/arcreach-deploy` under an exclusive lock.

### CI/CD Workflow

The GitHub Actions pipeline in [.github/workflows/azure_arcreach-app.yml](.github/workflows/azure_arcreach-app.yml) triggers on pushes to the `azure` branch and on manual `workflow_dispatch`. Runs queue in order (`cancel-in-progress: false`), and third-party actions are pinned to commit SHAs:

1. **`test`**: Boots a `postgres:16-alpine` service container (`arcreach_test`) on Node.js 22, runs `npm ci`, `npx prisma db push --skip-generate`, and `npm run seed:dev`, inserts a verified test sender domain (`example.com`), runs `npm run test:ci`, starts `npm run dev` until `/login` returns HTTP `200`, and executes `ARCREACH_INTEGRATION_TESTS=true npm run test:integration`.
2. **`build`**: After `test` succeeds, runs `npm ci`, `npx prisma generate`, and `npm run build` on Node.js 22 to confirm the production bundle compiles cleanly.
3. **`deploy`** *(pushes to `azure` only; skipped on manual `workflow_dispatch`)*: Signs `{"ref":"refs/heads/azure","sha":"<commit_sha>"}` with `${timestamp}.${body}` using HMAC-SHA256 under the `HOMELAB_DEPLOY_SECRET` repository secret and posts to `https://arcreach.thejobshelpers.com/_hooks/deploy` with `X-Deploy-Timestamp` and `X-Deploy-Signature` headers.

### Deploying Updates and Schema Changes

Automated webhook deployments **never mutate the PostgreSQL schema**. During `/usr/local/bin/arcreach-deploy`, Prisma compares `schema.prisma` against the live database and aborts the deploy with the schema diff if any table, column, or index differs.

When releasing changes that modify [schema.prisma](schema.prisma) or require data migrations:

1. Run any pre-schema cleanup scripts in dry-run mode first, then with their write flag.
2. Push the updated code to `azure` (or fetch it on CT 211) and apply the schema change explicitly on the container with `/usr/local/bin/arcreach-deploy --push-schema` (stopping the send worker first whenever a migration requires quiescent writes).
3. Run any post-deploy maintenance scripts listed for the release.

#### One-Off Maintenance Scripts

All maintenance utilities live under `scripts/` and run in **read-only / dry-run mode by default** unless passed their explicit write flag (`npx tsx scripts/<name>.ts`):

| Script | Purpose | Write Flag | Prerequisites |
|---|---|---|---|
| [scripts/clear-lead-placeholders.ts](scripts/clear-lead-placeholders.ts) | Clears legacy placeholder names (email local-part) and companies (`Unknown`, `Self Employed`, `External Node`) created by older imports | `--apply` | Run before `normalize-lead-emails.ts` |
| [scripts/normalize-lead-emails.ts](scripts/normalize-lead-emails.ts) | Trims and lowercases lead email addresses and merges case-variant duplicate leads into `LeadAlias` | `--apply` | `LeadAlias` table pushed and send worker stopped (`SEND_WORKER_ENABLED=false`) during the run |
| [scripts/backfill-suppression.ts](scripts/backfill-suppression.ts) | Adds existing `Unsubscribed`, `Bounced`, and `Invalid` leads to `SuppressedEmail` and pauses their active enrollments | `--apply` | `SuppressedEmail` table pushed |
| [scripts/backfill-group-enrollments.ts](scripts/backfill-group-enrollments.ts) | Reports mailable leads in campaign audience groups that lack an enrollment (`--campaign=<id>` filters specific campaigns) | *(read-only)* | None |
| [scripts/encrypt-mailbox-secrets.ts](scripts/encrypt-mailbox-secrets.ts) | Encrypts legacy plaintext mailbox IMAP passwords under `SECRETS_KEY` | `--write` | Production `SECRETS_KEY` loaded in environment |
| [scripts/audit-dispatches.ts](scripts/audit-dispatches.ts) | Backfills unambiguous `stepOrder` values and deletes duplicate `Sent` dispatches | `--backfill`, `--fix` | Current `schema.prisma` pushed |
| [scripts/reset-campaign-history.ts](scripts/reset-campaign-history.ts) | Exports campaign history outside the repository (`--out`), applies specified lead/suppression flags, and deletes all campaigns, dispatches, events, and enrollments while keeping leads, groups, templates, mailboxes, and `SuppressedEmail` | `--apply` (with `--out`, `--expect-dispatches`, `--expect-host`, `--azure-dropped`, `--clock-skew`, `--save-progress-groups`) | No active or sending campaigns and a verified database backup |

---

## Running Automated Tests

ArcReach uses **Vitest** ([package.json](package.json)) across two isolated suites:

1. **Unit tests** ([tests/unit](tests/unit), mocked database, no running server required):
   ```bash
   npm run test
   ```
   Interactive watch mode and CI execution:
   ```bash
   npm run test:watch
   npm run test:ci
   ```

2. **Linting:**
   ```bash
   npm run lint
   ```

### Integration Tests

The integration suite ([tests/integration](tests/integration)) exercises live HTTP endpoints against a running server and mutates its database (creating and cleaning up leads, groups, mailboxes, templates, a draft campaign, a user, and global settings). `npm run test` excludes it, and [tests/integration/guard.ts](tests/integration/guard.ts) refuses to run unless all three safeguards hold:

- **`ARCREACH_INTEGRATION_TESTS=true`** is set in the shell environment for that invocation (do not place it in `.env`).
- **`DATABASE_URL`** targets a local host (`localhost`, `127.0.0.1`, `::1`, or a Unix socket) or a dedicated test database name (such as `arcreach_test`), never a shared or production database.
- **Server database match**: the running server reports the seeded dev admin `admin-id-999` matching `DATABASE_URL`.

To run integration tests locally against a scratch database:

1. Point `DATABASE_URL` at a local test database (e.g. `postgresql://postgres:postgres@localhost:5432/arcreach_test`), then run `npx prisma db push` and `npm run seed:dev`.
2. Ensure at least one verified sender domain is configured in **Settings** (or in `GlobalSettings.azureSenderDomains`).
3. Start `npm run dev` against that database, then in a second terminal with the same `DATABASE_URL`:
   ```bash
   ARCREACH_INTEGRATION_TESTS=true npm run test:integration
   ```
   In Windows PowerShell:
   ```powershell
   $env:ARCREACH_INTEGRATION_TESTS = 'true'; npm run test:integration
   ```

`afterAll` hooks delete every entity created during the run and restore modified global settings and admin profile fields even if an assertion fails mid-suite.
