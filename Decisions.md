# Decisions

A log of choices that look odd until you see the failure mode they avoid.
Most of the reasoning below is lifted straight from comments already sitting
next to the code — this page exists so you don't have to go find them.

## Container Apps, not Kubernetes

Full writeup: [why not Kubernetes](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/architecture/why-container-apps.md).

Short version: the workload is three stateless services and a queue worker
against one Postgres database, idle most of the year and busy for about two
weeks. The cost gap (~$38–137/month on Container Apps vs. a flat ~$352/month
for AKS) is the smaller argument. The larger one is that **this team turns
over every year** — AKS means somebody owns node pools, an ingress
controller, cert-manager, and cluster upgrades, and that person graduates.
What's left behind is a cluster nobody can safely touch the week it matters.
Container Apps has no control plane to inherit.

Cost: a cold start after scale-to-zero is ~22 seconds against staging — fine
for an organizer opening a console, not fine for an applicant on a deadline,
which is why `warmReplicas` exists and why production runs it at the default
instead of staging's zero.

## The rewrite proxy, not CORS + `SameSite=None`

Every frontend proxies `/api/*` to harbor through its own origin rather than
calling it cross-origin. The session cookie is `SameSite=Lax`; a browser will
not send a `Lax` cookie on a cross-site fetch. The fix that actually works
without giving anything up is a same-origin rewrite. The fix that's usually
reached for instead is `SameSite=None`, which makes the browser attach the
cookie to requests from *any* site — handing back the CSRF protection `Lax`
exists to provide, in exchange for a convenience (calling the API directly)
that the rewrite gets for free anyway.

Cost paid for this: `API_ORIGIN` is read at build time, not request time, so
an environment variable change needs a commit that touches the portal's own
directory before it takes effect — see the comment block at the top of
`src/portaladmin/next.config.ts`, `src/portalweb/next.config.ts`, and
`src/portalforms/next.config.ts`. See [Architecture](Architecture.md) for the
full request trace this makes possible.

## Copy-on-write templates

Editing a mail template writes a **new row** and retires the old one, rather
than updating in place. From `0017_template_authoring.sql`:

`notify.campaigns.template_id` is a foreign key to one specific row, and a
campaign is the record of what actually got mailed. If editing updated in
place, every sent campaign's `template_id` would point at a row whose wording
has since changed — "what did we send on the 14th" would answer with today's
draft, not the 14th's. Retired rows are never deleted (the foreign key
wouldn't allow it), and a template's key is only unique among *live* rows
(`CREATE UNIQUE INDEX templates_live_key ... WHERE superseded_at IS NULL`), so
a template with four retired versions behind it is still one template to
everything that reads by key.

This also makes an existing safety check mean something: `CampaignEndpoints`
already refused to send when a campaign's approved template had changed out
from under it. Before copy-on-write, that could only fire if someone deleted
a row. With it, the check fires exactly when it was written for — the wording
changed after an approver signed off on it.

The cost: every edit is a new row, forever, and a template's `kind` (which
decides send priority and sending domain) is enforced immutable across every
version by a trigger, because flipping a `magic_link` template to
`broadcast` would silently move a sign-in link into the slow lane.

## Permissions, not teams

Access is checked against permission strings
(`src/atlas/MorganHacks.Identity/Domain/Permission.cs`), never against team
membership. `RequirePermission.cs`'s own comment states the trade directly:
`Can(Permission.ApplicationsDecide)` rather than `IsInTeam("registration")`,
because role checks scattered through endpoints turn every team
reorganization into a code change, where permission checks make it a data
change.

`Permission.cs` is also explicit about *why* some permissions are split finer
than seems necessary — e.g. `ApplicationsView` (a large group: comms, for
segments; logistics, for headcount) is separate from
`ApplicationsViewResponses` (reading what people actually wrote) and from
`ApplicationsExport` (taking a copy out of the system). The separations exist
because different audiences legitimately need different slices, and the
`Sensitive` set (`ApplicationsExport`, `EmailSendBroadcast`,
`PeopleGrantPermissions`, `SponsorsViewFinancials`) is the four permissions
that move PII out of the system or change who can — the ones that get a
confirmation step and a notification.

The cost: every new capability means deciding, by hand, which existing
permission it belongs under or whether it needs its own — there's no role
hierarchy to fall back on, and `Permission.cs`'s remarks show that decision
being made explicitly, case by case, rather than by a rule.

## Postgres as the mail queue

`notify.messages` is the send queue, claimed with
`FOR UPDATE OF q SKIP LOCKED` (`src/lark/MorganHacks.Lark.Data/Data/MessageQueue.cs`)
rather than through SQS, Azure Service Bus, or any dedicated broker. The
comment on `MessageQueue` says it plainly: there is no separate queue system
because Postgres does this natively, and that's one fewer thing to run, pay
for, and have fall over at 2am during registration week.

`SKIP LOCKED` is what makes this safe with multiple lark workers running with
no coordination between them — each claims a disjoint batch instead of
blocking on the others. The queue is explicitly at-least-once, not
exactly-once: a worker that sends and then dies before recording it will send
again. That's the right way round for this system — a duplicate acceptance
email is awkward, a missing one costs an attendee a hackathon.

Cost: the whole queue competes for connections and I/O with the application
data living in the same database, and there's no independent scaling story
for "lots of mail" versus "lots of application traffic" — acceptable here
because the volume (a few thousand messages a year) is nowhere near where
that would matter, not because the coupling is free in general.

## `features.json` as the lowest-priority configuration source

From `libs/features/MorganHacks.Features/Features.cs`: the flags file is
inserted at position `0` in the configuration sources —
`builder.Configuration.Sources.Insert(0, source)` — specifically so it is the
**lowest**-priority source, not the highest. `IConfiguration` resolves by
last-source-wins, and the host has already added environment variables
before `AddFeatures()` runs. Appending the file (the natural-looking thing to
do) would put it *above* those variables, and
`ENABLE_HACKER_PORTAL_FEATURE=false` set in a container would be read and
then silently overruled by whatever's baked into the image beside it — which
defeats the entire reason the environment-variable override exists: being
able to flip a flag off in an emergency without rebuilding and redeploying.

The 404-vs-403 choice for a flagged-off endpoint is equally deliberate
(`RequireFeature` in the same file): a feature that's off should be
indistinguishable from a feature that was never built. 403 tells a caller
"there's something here and you can't have it," which is a different, wrong
sentence for a feature nobody's supposed to know exists yet.

## DbUp migrations, append-only

Every script in `src/atlas/MorganHacks.Migrations/Scripts` runs, in order, in
every environment, forever (`0000_schemas.sql`'s own comment: "This file only
creates schemas. Tables are owned by the numbered scripts after it — do not
add DDL here, or local and deployed databases drift and the drift is
invisible"). There is no "edit an old migration" — by the time something
needs to change, a later numbered script does it, and the history of *how*
the schema got here stays legible and reproducible from an empty database.

Migrations run as their own job, deployed and completed before the services
that depend on the new schema — `platform.bicep`'s own comment explains why
`apps.bicep` is a separate template: one combined deployment would put new
code in front of an old schema for however long the migration job takes, and
that window is where every migration bug lives.

Cost: there is no "just fix the migration" when one has a bug after it's
shipped anywhere — the fix is always a new migration, even for something as
small as a typo, because the append-only guarantee is what keeps every
environment's schema history identical and trustworthy.

## Production in East US 2, staging in Central US

From `deploy/azure/prod.bicepparam` and `deploy/azure/naming.md`: Central US
(`centralus`, in Iowa) was the original region, chosen because East US was
capacity-restricted for this subscription and refused to provision Postgres
at all. That's still true and still why staging is there.

Production moved to East US 2 because of the rewrite-proxy decision above:
every frontend relays its API calls through Vercel, which serves this project
from `iad1` in northern Virginia. Centralus (Iowa) made that relay a genuine
cross-country round trip on *every single request* a real applicant or
organizer made. East US 2 is the same metro area as `iad1`, so the hop stops
being one worth measuring — and it happens to also be closer to where the
people using this actually are (Maryland and the schools around it).
Production Postgres is also slightly cheaper there (`$0.017/hour` B1ms vs.
`$0.01921` in Central US).

The shared container registry stays in Central US on purpose, via a
*separate* `sharedLocation` parameter in `main.bicep` and `apps.bicep` — not
because anyone wants it there, but because **a resource cannot change
region**. Pointing the registry's location at `eastus2` fails outright with
`InvalidResourceLocation` and would take down deployment for every
environment at the first stage, before anything environment-specific is even
evaluated. Moving the registry means creating a second one under a new name
and repointing every environment at it — `main.bicep` calls this out as "not
a knob to turn casually."

## Résumé access by short-lived user-delegation SAS

Résumés live in a private Azure Blob container
(`allowBlobPublicAccess: false`) with **`allowSharedKeyAccess: false`** on
the storage account — there is no account key at all, for anyone, ever
(`platform.bicep`). The only way in is an identity Azure can revoke and
audit. Every read atlas issues is a user-delegation SAS
(`src/atlas/MorganHacks.Applications/Storage/AzureResumeStore.cs`) signed for
five minutes, carrying its own content type and disposition baked into the
signature — so a link that leaks (forwarded in an email, pasted somewhere) is
a link that has already stopped working by the time anyone follows it out of
context, and an anonymous request straight at the blob URL 404s whether or
not someone guessed the path.

The alternative rejected here is a public container, or an account key held
in configuration — both are a single static credential that doesn't expire
and can't be scoped to one file or one reviewer. The container is reachable
from the public internet (`publicNetworkAccess: 'Enabled'`) rather than
behind a private endpoint, and that's named explicitly as the trade: a
private endpoint would mean proxying every résumé byte through atlas instead
of letting a reviewer's browser hit Blob Storage directly. The access control
here is the signature and its five-minute life, not the network.
