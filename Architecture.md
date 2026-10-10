# Architecture

How the six services fit together, for somebody about to change one of them.
For where each service deploys and what environment maps to what domain, see
[deployments](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/architecture/deployments.md).
For why the backend runs on Container Apps rather than Kubernetes, see
[why not Kubernetes](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/architecture/why-container-apps.md).
This page does not repeat either — it goes one level deeper on how a request
actually moves and why the pieces are shaped the way they are.

## The six services

| Service | Runs on | Public? | What it is |
|---|---|---|---|
| `portalweb` | Vercel | yes | public site + the gated hacker portal (same app) |
| `portaladmin` | Vercel | yes | organizer console, RBAC'd by permission |
| `portalforms` | Vercel | yes | the public application form, one per event code, no session |
| `harbor` | Azure Container Apps | yes — the only one | reverse proxy, strips identity headers, rate limits |
| `atlas` | Azure Container Apps | no — internal ingress only | the API: sessions, permissions, applications, forms, mail triggers |
| `lark` | Azure Container Apps | no — no ingress at all | polls `notify.messages` and sends through SES |

Nothing in a browser ever holds an Azure hostname. Every frontend reaches the
backend through its own origin, via a rewrite, which lands on harbor.

## Trace 1: an applicant submits the public form

1. The applicant is on `forms.morganhacks.com` (or `forms-stg...` in staging),
   which is `portalforms` on Vercel. There is no session and no cookie — the
   code in the form's URL is the entire permission.
2. The page's own fetch to `/api/forms/<code>` never leaves
   `forms.morganhacks.com`. Next's rewrite (`src/portalforms/next.config.ts`)
   turns that into a server-to-server call from Vercel to
   `${API_ORIGIN}/api/forms/<code>` — `API_ORIGIN` is harbor's hostname for
   whichever environment this build was built for.
3. Harbor receives `/api/forms/<code>`. `IdentityMiddleware` strips any
   caller-supplied `X-Person-Id` / `X-Permissions` first, unconditionally —
   there's nothing to strip here since there's no session, but the same code
   path runs regardless of who is calling. The `forms` route in
   `MorganHacks.Harbor/appsettings.json` matches, removes the `/api` prefix,
   and YARP forwards to atlas's internal address.
4. Atlas's `PublicFormEndpoints` serves the form definition (`GET`) or accepts
   an answer set (`POST`), gated by `RequirePermission.cs`'s absence — these
   routes carry no `RequireSession`/`RequirePermission` filter at all, because
   there is no identity to check; the form code *is* the check.
5. A submission writes into the `applications` schema. If the form requires a
   sign-in step (an applicant checking status later), atlas enqueues a row
   into `notify.messages` — see the mail pipeline below — and the applicant's
   browser never talks to lark, SES, or atlas's database directly.

Harbor's `standard` rate-limit policy covers this route rather than
`auth-strict`, because the same route serves reads (a lecture hall opening one
link at once) as well as the one submit that should actually be throttled;
atlas throttles the submit itself.

## Trace 2: an organizer loads the console

1. The organizer is signed in at `admin.morganhacks.com` (`portaladmin`),
   holding a `mh_session` cookie set by a previous Google OAuth round trip
   that landed back on this same origin (never on an Azure hostname — see
   below).
2. On load, the page calls `/api/auth/me`. The rewrite in
   `src/portaladmin/next.config.ts` sends that to
   `${API_ORIGIN}/api/auth/me` — same mechanism as the forms trace, same
   reason.
3. Harbor's `auth-me` route matches ahead of the general `auth` route (see the
   comment in `appsettings.json`): `/auth/me` is cheap and gets hit on every
   page render, so it sits under the generous `standard` policy rather than
   `auth-strict`, which is reserved for the sign-in request itself.
4. `IdentityMiddleware` strips any inbound `X-Person-Id`/`X-Permissions` —
   again, defense in depth, not the mechanism that actually authenticates this
   request. The browser's `mh_session` cookie rides along unmodified.
5. Atlas's `AuthEndpoints.WhoAmI` reads the cookie directly off the forwarded
   request and resolves it through `SessionService` against
   `identity.sessions`. **Atlas validates its own sessions; it does not trust
   a header from harbor to say who the caller is.** `IdentityHeaders.cs`
   documents this directly: the headers exist and are named in one place so
   that if atlas ever does start trusting a forwarded identity, there is one
   place that enforces the strip — but today the enforcement is redundant
   with atlas re-checking the cookie itself, which is why the whole thing is
   safe even though harbor doesn't (yet) set those headers.
6. Later calls — say, the applications queue — go through
   `RequirePermission(Permission.ApplicationsView)` (`RequirePermission.cs`),
   which re-validates the session from the database on every request (not
   from a cached claim) and then asks `PermissionService` whether this person
   holds that permission string. See [Decisions](Decisions.md) for why that
   check is a permission string and never a team membership.

## Why every frontend proxies `/api/*` to harbor, rather than calling it cross-origin

This is the single decision everything above depends on, and it's spelled out
in the comments at the top of each portal's `next.config.ts`
(`src/portalweb/next.config.ts`, `src/portaladmin/next.config.ts`,
`src/portalforms/next.config.ts`):

The session is a cookie with `SameSite=Lax`. A browser will not attach a
`Lax` cookie to a cross-site fetch — so a portal on `admin.morganhacks.com`
calling an API on some `*.azurecontainerapps.io` hostname simply could not
authenticate the request; the cookie would never arrive. The standard fix for
that is `SameSite=None`, which makes the cookie attach to *any* site's
requests — including ones a malicious page makes on a victim's behalf — which
is exactly the CSRF protection `Lax` exists to provide. Giving that up to make
cross-origin calls work is a worse trade than not making cross-origin calls.

Proxying through a rewrite means the browser only ever has one origin to talk
to. The cookie stays `Lax` and host-only, harbor's hostname is never written
into any page a browser loads, and the Google OAuth redirect lands back on
the portal's own origin rather than on an Azure hostname nobody recognizes.
`portalforms` has no session at all, but the same rewrite buys it something
else: no CORS configuration and no preflight on the one night several hundred
people are submitting at once.

The cost is real and worth naming: `API_ORIGIN` is read at *build* time, not
request time (the rewrite is baked into the Next build), so changing it needs
a commit that touches the app's own directory and a rebuild — not a Vercel
dashboard edit. Each portal's `ignoreCommand` can also cancel a rebuild that
would have picked up a changed variable; see
[deployments](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/architecture/deployments.md)
for the portalforms build-skip bug this caused in practice.

## Harbor: the only public backend

Harbor (`src/harbor`) is the one Azure service with `external: true` ingress
(`deploy/azure/modules/apps.bicep`). Atlas is declared with `external: false`
in the same file — unreachable from the internet at all, reachable only from
inside the Container Apps environment, which in practice means from harbor.
Lark has no ingress configuration whatsoever.

What harbor does on every request, in order (`Program.cs` spells out why the
order is not arbitrary):

0. **Resolve forwarded headers** — `ForwardLimit` is configured per
   environment because trusting the wrong number of proxy hops is a security
   bug in either direction (see `deployments.md`'s "Trusted proxies"
   section for the measured failure).
1. **Correlation id** — stamped before anything else sees the request.
2. **Rate limiting** — cheap, so it rejects before any lookup is paid for.
3. **Strip caller identity, unconditionally** — `IdentityMiddleware` removes
   any inbound `X-Person-Id` / `X-Permissions` *before* anything downstream
   looks at them, regardless of whether a session exists or which route this
   is. The comment in `IdentityHeaders.cs` is blunt about why: forwarding a
   caller-supplied `X-Person-Id` is a straight impersonation hole, and
   stripping it only sometimes is the same bug with extra steps.
4. **Forward** — YARP (`MapReverseProxy()`) proxies to atlas by route, per the
   table in `appsettings.json`, with the `/api` prefix removed. Every
   `ReverseProxy:Routes` entry does this prefix strip — pointing a route
   straight at atlas without it 404s, because atlas serves `/forms`, not
   `/api/forms`.

Harbor also owns the per-IP rate limiting that actually matters in practice:
`auth-strict` (10/15min) for `/api/auth/*` except `/me`, a generous `webhook`
policy for the SNS callback (volume there is meaningful signal, not abuse),
and `standard` for everything else. It partitions these on
`ClientAddress.ForRateLimit`, which prefers `X-Real-IP`/
`X-Vercel-Forwarded-For` over the raw connection — because both portals call
harbor from their own Vercel server, not from the browser, so the raw
connection is Vercel's address for every applicant on earth.

## The data model

One Postgres database, one schema per module (`0000_schemas.sql`):

| Schema | Owned by | Holds |
|---|---|---|
| `identity` | atlas / Identity module | people, sessions, permission grants, teams |
| `applications` | atlas / Applications module | forms, form versions, applications, answers, audit trail |
| `profiles` | atlas / Profiles module | hacker-portal profile data |
| `notify` | lark | templates, campaigns, messages (the send queue), suppressions |

Migrations are append-only DbUp scripts in
`src/atlas/MorganHacks.Migrations/Scripts`, numbered and run in order against
every environment forever — see [Decisions](Decisions.md). Only atlas runs
migrations; lark and harbor only ever read/write the schemas they already
know about (`notify` and none, respectively).

## The mail pipeline

1. **Enqueue.** Anything that needs to mail somebody — a sign-in link, an
   acceptance decision, a broadcast — calls `MessageQueue.EnqueueTransactionalAsync`
   (`src/lark/MorganHacks.Lark.Data/Data/MessageQueue.cs`) or the campaign
   path, which inserts a row into `notify.campaigns` and one into
   `notify.messages` with the subject/body already rendered at enqueue time.
2. **Claim.** Lark polls on a timer and claims a batch with:
   ```sql
   ... WHERE q.status = 'pending' AND (q.next_attempt_at IS NULL OR q.next_attempt_at <= now())
       ... ORDER BY q.priority, q.created_at LIMIT @batch
       FOR UPDATE OF q SKIP LOCKED
   ```
   `SKIP LOCKED` is what lets several lark workers run with zero coordination
   between them — each claims a disjoint batch instead of blocking on the
   others. This is Postgres doing the job a dedicated broker would otherwise
   do; see [Decisions](Decisions.md) for why that's the whole broker.
3. **Send.** Claimed rows go out through `SesEmailProvider` over SES. A
   crashed worker leaves a row `sending` with a `locked_until`; a sweeper
   (`SweepExpiredLocksAsync`) returns it to `pending` once that lock expires,
   charging it an attempt so a poison message eventually gives up rather than
   looping forever.
4. **Events come back.** SES publishes bounce/complaint/delivery events to an
   SNS topic (`arctic-ses-events-<env>`), which is subscribed to a webhook —
   `/api/webhooks/ses` on the **console's** host, not the public site's,
   because that's where the webhook endpoint is implemented. Harbor's
   `webhook` rate-limit policy is deliberately generous because SNS delivers
   bounce notifications in bulk after a blast and throttling them would lose
   the record of who bounced. The full diagnostic path for when this chain is
   silently broken is
   [mail-is-not-arriving](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/runbooks/mail-is-not-arriving.md).

A message only reaches `delivered` through that webhook. `sent` means SES
accepted the hand-off; the queue has no way to know the difference between
"delivered" and "sent and silently dropped" without the SNS round trip
actually being wired up.

## Shared libraries (`libs/`)

| Library | For |
|---|---|
| `libs/features/MorganHacks.Features` | The `IFeatures` flag reader — `features.json` plus environment-variable overrides. See [Decisions](Decisions.md) for the ordering that makes the override actually win. |
| `libs/observability/MorganHacks.Observability` | Correlation IDs, structured logging setup, Sentry redaction, and `ClientAddress` — the shared logic for deciding who a caller really is behind a proxy, used by both harbor and atlas. |
| `libs/audit/MorganHacks.Audit` | `AuditContext.SetActorAsync` — names the acting person on a Postgres transaction (`app.actor_id`, set transaction-local) so the database's own audit triggers can record who did something, without the database ever knowing what a person's name or address is. |
| `libs/ui` | The shared design tokens and a handful of small, duplicated-across-portals TS/CSS modules (announcements, form theming, error toasts) — not a component library, just the palette and a few behaviors every portal needs identically. |

Each portal's `next.config.ts` points its bundler root at the repository root
specifically so it can resolve `libs/ui/tokens.css` — deploying any portal
therefore needs `libs/` present, not just that portal's own directory.
