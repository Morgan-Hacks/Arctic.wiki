# Glossary

The vocabulary used in code, PR titles and log lines. If a term you're
looking for isn't here, it probably belongs in one of the in-tree docs
instead — see [Home](Home) for where those live.

## The six services

**atlas, harbor, lark, portaladmin, portalweb, portalforms** are names, not
acronyms. `deploy/azure/naming.md` and every service's own README spell them
out lowercase and un-expanded — there is nothing to decode. Each one describes
the role, not a technology:

- **atlas** — the API. Everything the system knows (applications, forms,
  people, templates, campaigns, audit) is held here. Internal ingress only;
  nothing reaches it except through harbor.
- **harbor** — the gateway. The only backend with a public hostname. A harbor
  is where traffic from outside is let in and sorted; this one strips any
  identity header a caller sent itself and forwards what's left to atlas. It
  does not decide who may do what — atlas does that.
- **lark** — the mail worker. No ingress; it polls a Postgres queue and sends
  through AWS SES. It never scales to zero in production, because a queue
  with no worker fails silently — nothing would ever wake it back up.
- **portaladmin** — the organizer console.
- **portalweb** — the public site and the gated hacker portal.
- **portalforms** — the public form, reachable by a code with no sign-in at
  all.

See each service's own `README.md` under `src/<service>/` for the fuller
reasoning, and `deploy/azure/naming.md` for how their Azure resource names are
built from them (`ca-harbor-staging`, `ca-atlas-prod`, and so on).

## Database and migrations

**DbUp** — the .NET library `MorganHacks.Migrations` uses to apply schema
changes. It runs each script in `Scripts/` inside its own transaction, in
filename order, and records which ones it has already run by name.

**Migration** — one SQL file in `src/atlas/MorganHacks.Migrations/Scripts/`,
numbered (`0047_template_form.sql`) and never edited after it merges. DbUp
tracks which scripts have run by filename, not by content — so an environment
that has already applied a script won't re-run it even if the file is later
changed, but a brand-new environment runs every script in order and would get
the edited version. Editing history therefore makes old and new environments
disagree about the schema silently. `MorganHacks.Migrations` is the schema's
**only** owner; no other service, including lark, migrates anything.

## Azure and deployment

**Container Apps** — Azure's serverless container platform. Hosts atlas,
harbor and lark. Chosen over AKS; see [Decisions](Decisions) for why.

**Bicep** — Azure's declarative infrastructure language. `deploy/azure/*.bicep`
describes the resource groups, the Container Apps, the database and everything
around them; applying it is `deploy/azure/deploy.sh`.

**KEDA** — the event-driven autoscaler built into Container Apps. Used to let
lark scale between zero and one replica based on a custom query against
`notify.messages` (count of rows actually due to send) rather than on CPU or
HTTP traffic, which a worker with no ingress has none of. Its Postgres scaler
speaks `libpq`-style connection strings (space-separated, lowercase keys),
which is a different format from the Npgsql keyword string the rest of the
system uses — passing the wrong one makes the scaler fail silently and leaves
lark at zero replicas while everything else reads green.

**OIDC federated credential** — how GitHub Actions authenticates to Azure with
no stored secret. The workflow proves which repository and which GitHub
environment it's running as, and Azure trusts that exact pair via a federated
credential on the deploy identity (`id-mh-deploy`). Nothing can leak because
nothing is stored.

## Identity and sessions

**Magic link** — the passwordless sign-in mechanism for hackers. A short-lived
(15 minute) one-time token mailed to an address; no password is ever created,
stored or reset. Short-lived because the link is a bearer credential sitting
in an inbox, and inboxes get forwarded, backed up and shared.

**Session cookie / `SameSite=Lax`** — the cookie atlas sets after a successful
sign-in. `SameSite=Lax` lets it survive the top-level navigation from clicking
a magic link in an email, while still refusing to be sent on a cross-site
`fetch`. That's why each frontend proxies `/api/*` to harbor from its own
origin instead of calling it directly from the browser: a cross-origin call
would never carry the cookie, and the usual workaround (`SameSite=None`) gives
up the CSRF protection Lax exists for.

## Mail, templates and campaigns

**Merge field / placeholder** — a `{{name}}` token in a template that gets
filled in per recipient when a message renders. The list of what's fillable is
derived from the real columns on `applications.applications`
(`ApplicantColumns.Mergeable`), not hand-maintained, so a placeholder can't be
offered unless there's a column to fill it from — and a test checks the
declared list against the live schema so the two can't drift apart.

**Template** — a reusable message definition stored in `notify.templates`,
keyed by name (e.g. `magic_link`). Editing a template writes a **new row** and
retires the old one by setting `superseded_at`; a key that's been edited more
than once has several rows and only the one with `superseded_at IS NULL` is
current.

**Campaign** — a specific send of a template to a segment of people. A
campaign has two names on it, not one: the person who drafted it and the
person who approved it, and sending refuses when they're the same person —
deliberately, because an email that already reached people can't be recalled
the way a wrong status or a wrong export can be undone.

**Form version** — a snapshot of a form's questions. Saving a draft doesn't
change what applicants see; publishing does, by retiring whatever version was
previously published and making the draft live, in one transaction. At most
one published version exists per form at a time, enforced by a unique index.

**Application status** — where one application sits in the pipeline:
`Incomplete`, `Submitted`, `UnderReview`, `Accepted`, `Rejected`,
`Waitlisted`, `Confirmed`, `Declined`, `Expired` (set by the system when the
RSVP deadline passes with no answer), `CheckedIn`.

## Email delivery (SES)

**SES** — AWS Simple Email Service. `lark` sends every outbound message
through it.

**Configuration set** — an SES setting named on each send that tells SES to
publish bounce, complaint and delivery events to an SNS topic. Without one,
SES still accepts and "sends" the message — the row still reaches `sent` — but
a bounce two seconds later is never reported back, so `notify.suppressions`
never learns about a dead address.

**MAIL FROM** — the bounce-handling subdomain for a sending identity (for
example `bounce.auth.morganhacks.com` for `auth.morganhacks.com`). Each
sending domain has its own, set in SES rather than in the schema — there's
nothing in the repository that has to be kept in step with it.

**Suppression** — a row in `notify.suppressions` recording that an address
should not receive further mail, and why (`unsubscribed`, a hard bounce, a
complaint). The send queue checks this table as part of claiming a message,
not as a separate call, and an unsubscribe always wins over a later
suppression reason for the same address.
