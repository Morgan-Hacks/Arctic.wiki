# Security

Arctic runs the applicant pipeline for a few hundred people a year, which
means two things worth saying up front: the data is real (names, schools,
résumés, dietary and accessibility needs) and the team running it is small.
The design choices below trade a bit of latency and a bit of code for not
having to get a second thing right later. This page describes the model as
built — what exists, and why — not a list of things to go try.

## The trust boundary

Three services, one of which the internet can reach.

- **harbor** is a thin gateway. Its Container App ingress is `external: true`
  — the only one of the three that is.
- **atlas** holds the API, the sessions, and everybody's personal data. Its
  ingress is `external: false`: reachable from inside the Container Apps
  environment, not from outside it.
- **lark** sends mail. It has no ingress at all — it polls a queue on a
  timer and nobody calls it.

The interesting part isn't that harbor is public and the other two aren't.
It's what harbor does about it. A gateway in front of a trusting backend is
only as safe as the gateway, forever — every bug in harbor becomes a bug in
atlas. So atlas doesn't trust harbor. `IdentityMiddleware` strips
`X-Person-Id` and `X-Permissions` off every inbound request unconditionally,
before anything else looks at them, specifically so that a caller (or a bug
in harbor) sending `X-Person-Id: someone-else` can't hand out the ability to
act as them. The comment in that file calls this "the impersonation hole" —
stripping only when a session is absent, or only on some routes, is the same
bug with extra steps, which is why the strip happens first and always.

Atlas then resolves identity itself, from the session cookie harbor forwards
along, rather than from a header harbor set. That's the second half of the
same decision: harbor says a request arrived, atlas decides who it's from and
what they may do. If atlas were ever deployed reachable on its own, it would
still be safe, because it never believed the network position in the first
place.

## Sessions

Both magic links (hacker sign-in) and organizer sessions are opaque 256-bit
tokens, issued by `SecureToken.Issue()` in
`src/atlas/MorganHacks.Identity/Domain/SecureToken.cs`. The raw value exists
twice — once in the response that mints it, once in the recipient's cookie or
inbox — and never again. The database holds only `SHA256(raw)`. A leaked
database doesn't hand out live sessions or live login links; it hands out
hashes that can't be worked backward from 256 random bits.

Magic links are single-use, and "single-use" is enforced by the database, not
by application logic that could race itself. Consuming one is a single
conditional `UPDATE ... RETURNING` —

```sql
UPDATE identity.magic_link_tokens t
   SET consumed_at = @now
  FROM identity.people p
 WHERE p.id = t.person_id
   AND t.token_hash = @tokenHash
   AND t.consumed_at IS NULL
   AND t.expires_at > @now
   AND p.revoked_at IS NULL
RETURNING t.person_id
```

— rather than a `SELECT` followed by an `UPDATE`. Postgres holds the row lock
for the statement, so of two clicks landing in the same instant, exactly one
matches `consumed_at IS NULL` and wins; the other gets nothing back. This
isn't theoretical: mail clients and corporate link scanners prefetch URLs, so
the first "click" on a magic link is often a machine, and a check-then-write
would let both the scanner and the person through.

Sessions are deliberately not JWTs. A JWT is valid until it expires and can't
be taken back — revoke someone at 2pm against a token good until 3pm and
they keep an hour of access to applicant PII regardless. Instead,
`SessionService.ValidateAsync` re-checks the database on every request, and
revoking is a plain write that takes effect on the very next one. The cost is
a lookup per request, which at this scale is nothing next to being able to
actually remove someone's access immediately.

## Organizer sign-in

Organizers sign in with Google, through the authorization-code flow with
PKCE (`src/atlas/MorganHacks.Api/GoogleEndpoints.cs`). The flow mints a
random PKCE verifier and sends only its SHA-256 hash to Google, so an
intercepted authorization code is useless without the verifier atlas never
let out of its own cookies. It also mints a `state` value, bound to a
short-lived HttpOnly cookie, and the callback compares the two with
`CryptographicOperations.FixedTimeEquals` rather than `==` — a leaky,
early-exit string compare on `state` would let it be guessed a character at
a time, which is a real class of timing attack and not a hypothetical one.

The ID token Google returns is verified against Google's published JWKS
(`GoogleTokenVerifier.cs`), checking issuer, audience, signature, and
lifetime — and `email_verified` is required. An unverified address proves
nothing: anyone can put any address on a Google account they control until
Google itself has confirmed it, so a token claiming an unverified email is
rejected outright rather than trusted provisionally.

## Authorization

Permissions are strings (`src/atlas/MorganHacks.Identity/Domain/Permission.cs`),
checked per route with `RequirePermission(...)`, and the string is the thing
an admin reads on a grant screen — not a role name that has to be translated
into "what does that actually let them do." Holding `applications.view` is a
different, and much more common, grant than `applications.export`, which is
why they're separate permissions rather than one with a mental asterisk.

A permission check answers "may this person do this kind of thing," not "may
this person do this to this specific row," so the applicant-facing stores
answer the second question themselves. Every query in
`PostgresApplicantPortalStore` narrows on the caller's own person id inside
the SQL — through a shared subquery, not through an id read off the request:

```sql
WHERE a.id = (<the caller's own application, by session person id>)
```

An applicant can hold a valid session and a valid permission and still never
reach anyone else's row, because the row they can reach was never a function
of anything they sent — only of who they are.

## Uploads

Résumés are validated by content, not by the name attached to them.
`ResumeFile.Inspect` requires the `%PDF-` magic bytes at offset zero;
a `.pdf` extension on a filename is a claim by whoever uploaded it and costs
nothing to fake, so it decides nothing. The storage key is a fresh GUID
(`ResumeFile.NewKey`), never built from the uploaded filename — a filename is
attacker-controlled text, and `../../something` or two names differing only
by case both do real damage the moment a storage key is built out of one.

The container (`AzureResumeStore`) is created with `PublicAccessType.None`
and is never made otherwise, so an anonymous request straight at a blob URL
is a 404 whether or not somebody guessed the key. Every read goes through a
user-delegation SAS, scoped to one blob, read-only, expiring in five minutes,
with its content type and `Content-Disposition` pinned into the signed
query string so the link can't be reinterpreted by the request that follows
it. The storage account itself has `allowSharedKeyAccess: false`
(`deploy/azure/modules/platform.bicep`), so there is no account key sitting
in configuration anywhere to leak in the first place — links are signed with
a delegation key fetched from Azure for the occasion, using the identity
atlas already runs as, and revoking that identity's role is what ends the
ability to hand out links at all.

## SSRF defence

Two features fetch a URL the caller chose: importing an email template from
a link, and previewing a link pasted into a form (`TemplateHtmlImporter.cs`,
shared by `FormLinkPreview.cs`). Both go through the same guard rather than
two similar ones that could drift apart.

The obvious check — resolve the hostname, reject it if it's private, then
connect — has a gap: nothing stops the name resolving differently between the
check and the connection. The guard closes that by resolving DNS inside a
`SocketsHttpHandler.ConnectCallback`, at the moment of connecting, and
testing the actual address that's about to be dialed against a block list
covering loopback, link-local, CGNAT, and the other reserved ranges —
including `169.254.0.0/16`, which is where a cloud provider's instance
metadata endpoint lives. A redirect doesn't get a free pass either: redirects
are followed manually, each target re-resolved and re-checked the same way,
capped at three hops, rather than handed to the HTTP client's own
follow-redirects behavior, which would skip the check on every hop after the
first.

## Email rendering

Two different documents get built out of other people's text, and they're
handled differently on purpose. Applicant answers merged into a template —
someone's name, their school, a free-text response — are HTML-escaped at
merge time (`WebUtility.HtmlEncode`), because that text was never meant to be
markup and shouldn't be allowed to become any.

Organizer-authored template HTML is a different problem: the author is
trusted, but a pasted newsletter can carry a tracking pixel or a stray
`onerror` nobody meant to include, and a template is mailed to several
hundred people who can't be un-mailed afterward. `EmailHtml`
(`src/lark/MorganHacks.Lark.Data/Domain/EmailHtml.cs`) handles that with an
allow-list, not a deny-list: every tag and attribute not explicitly named is
dropped, so an attribute like `onclick` needs no special case to be removed
— it was simply never on the list of things kept. `<script>` and `<style>`
blocks go with their contents; no `href` or `src` may name a `javascript:`
or `data:` URL.

The console's own template preview takes a third precaution on top of both:
it renders the HTML inside `<iframe sandbox="">`, an empty sandbox token that
disables scripts, forms, and top-level navigation for whatever ends up in
that frame, regardless of what either of the two defenses above let through.

## Logging redaction

`libs/observability/MorganHacks.Observability/Redaction.cs` scrubs a fixed
list of sensitive keys — emails, phone numbers, names, dietary and
accessibility needs, the entire free-form `responses` set, résumé keys,
and anything that looks like a bearer credential (tokens, links, cookies,
client secrets) — before a log line or a Sentry report can carry them. It's
matched on key rather than on what a value looks like, because guessing the
shape of an email address and being wrong about somebody's is worse than
just not trying to guess. The project's own convention is to log a person's
id rather than their address; this is the net underneath that convention, for
the places someone forgets — a captured query string, a breadcrumb, an
exception message that happened to include what was being inserted.

## CODEOWNERS

`.github/CODEOWNERS` requires a review from one named owner on: `.github/`
itself (it can switch off every rule in it, and a workflow in there holds the
OIDC credential that deploys to Azure); the three backend services
(`src/atlas`, `src/harbor`, `src/lark` — sessions, permissions, and
everybody's personal data, plus the migrations under `src/atlas` that run
against every environment forever with no undo); `deploy/` and `libs/` (Bicep
and the deploy scripts, and the libraries all six services share — a bug in
one is a bug in six); and six specific front-end files, `next.config.ts` and
`lib/api.ts` in each of the three portals, because those are the files that
decide where the session cookie goes and who gets to attach it. Repointing
either one is how an organizer's session leaves the building, and it looks
like an ordinary front-end edit in a diff.

Everything else in the three front ends is deliberately unowned, so a copy
fix or a layout change doesn't wait on anyone. The rule isn't seniority — a
junior contributor can own a path and a senior one can be locked out of
approving their own change to it — it's blast radius: the paths listed are
the ones where a mistake is expensive, slow to notice, or impossible to take
back, and everything else gets to move at CI speed.

## Reporting a problem

If you find a security problem in Arctic, please open a **private security
advisory** on the repository rather than a public issue. A public issue on a
public repository is visible to anyone the moment it's filed, including
anyone looking for exactly that kind of report.
