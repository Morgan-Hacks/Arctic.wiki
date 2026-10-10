# Roadmap

Arctic is being built for MorganHacks' event in April 2027. This page says
what's running today, what's actively being worked, what's planned but not
started, and what the team genuinely hasn't decided yet. The last category is
not a smaller version of the others — some of these questions don't have an
obviously correct answer, and saying so here is more useful than pretending
otherwise.

## Built and running

- **Applications and forms.** Public forms (`PublicFormEndpoints`), the
  admin form builder (`AdminFormEndpoints`), and the response views
  (`FormResponseEndpoints`) are live. Forms can be answered signed-in or
  anonymously — see the anonymous-identity question below for the gap that
  comes with that.
- **Organizer review.** Applications can be viewed, decided on one at a
  time or in bulk, and noted, all gated by permission strings checked per
  route and, for applicant data, re-narrowed by the caller's own person id
  inside the SQL.
- **Email templates and campaigns, with merge fields.** Templates
  (`TemplateEndpoints`) and campaigns (`CampaignEndpoints`) support merge
  fields resolved by `MergeFields.cs` against the applicant's own data and
  the event's own dates — HTML-escaped on the way in, and the catalogue
  itself refuses to offer a field name that doesn't resolve to anything.
- **Automatic email triggers.** `TriggerEndpoints` and `TriggeredEmails.cs`
  fire mail off events — a form submission, a decision — rather than
  requiring an organizer to remember to send one.
- **Announcements.** Organizers can post a notice to everyone in the portal
  and take it back down (`AnnouncementEndpoints`), gated by its own
  permission rather than borrowing a broader one.
- **Check-in.** `POST /admin/check-in/scan` (`CheckInEndpoints.cs`) redeems
  a hacker's check-in code at the door, moves their application to
  `CheckedIn`, and treats two volunteers scanning the same person as a
  normal event rather than a conflict. There's no screen on the other end of
  it yet — see "in flight" below — but the endpoint and the permission that
  gates it (`checkin.scan`) are both real and in use.
- **Audit log.** Changes are recorded (`0010_audit.sql`, `AuditEndpoints`)
  and readable by anyone holding `audit.view`.
- **The hacker portal.** Built, and toggled by
  `ENABLE_HACKER_PORTAL_FEATURE`: **on** in Staging, **off** in Production as
  of this writing. It's a real feature flag check against the live GitHub
  environments, not a guess — Production is intentionally not serving it yet.

## In flight

Open pull requests, as of now:

- **#183** — truncates the long columns in the form responses table so the
  grid fits a normal screen without a sideways scroll inside a sideways
  scroll (closes #122).
- **#179** — a check-in desk UI in the organizer console for event day,
  behind `enable_check_in_desk`. Marked not ready to merge; the author
  flagged it as an early look pending logistics sign-off.
- **#178** — moves all three portals off a vulnerable Next.js range
  (16.0.0–16.3.7, GHSA-vcvr-r3jv-pc5j) to 16.4.0, closing a public RCE on
  the unauthenticated `next/og` image-response path that any crawler or
  link-preview bot can reach.
- **#173** — an opt-in reading mode (OpenDyslexic plus wider spacing),
  behind `enable_reading_mode_feature`, off by default.
- **#172** — adds rate limiting to the two public email endpoints
  (`/email/click/{id}`, `/email/unsubscribe/{id}`), which were the one
  unauthenticated pair in atlas without one; closes #129.

Open issues, as of now:

- **#182** — the `main` branch ruleset requires a passing CI gate but zero
  approving reviews, so any of the five people with push access can merge
  their own change once CI is green. Asks to raise that to one approval
  before applications open.
- **#176** — none of the three front ends set security headers (CSP,
  `X-Frame-Options`, `Referrer-Policy`, `X-Content-Type-Options`); verified
  against live production.
- **#132** — the template test-send route requires two permissions via two
  chained filters, and each filter independently re-validates the session
  and re-resolves permissions — correct, but two database round trips where
  one would do.
- **#129** — tracked by PR #172, above.
- **#128** — the merge-field editor shows an unknown placeholder name in red
  but doesn't stop the campaign from being saved with one in it, so a typo
  in a field name surfaces only when the send is attempted, after the
  person who typed it has moved on.
- **#122** — tracked by PR #183, above.

## Planned

`src/atlas/MorganHacks.Identity/Domain/Permission.cs` already names a second
phase of the product, in the permissions it defines but that no endpoint
yet checks:

- **Judging** — `judging.score_assigned`, `judging.view_all`,
  `judging.assign`. Nothing in the API reads any of the three.
- **Swag** — `swag.scan`, alongside check-in in the file's "Event ops"
  grouping, but unlike `checkin.scan` it isn't wired to a route.
- **Check-in stats** — `checkin.view_stats` is defined next to
  `checkin.scan`; the scan endpoint is built, the stats view is not.
- **Sponsors** — `sponsors.view`, `sponsors.edit`,
  `sponsors.view_financials`. None are referenced outside the permission
  catalogue itself.

This is a real roadmap rather than a guess at one: the permission strings,
their descriptions, and the comment marking them as a later phase are
already committed, which is a useful thing for a small team — the shape of
what comes after the applicant pipeline is written down in code that compiles
today, not only in someone's head.

## Open questions

Two things the team hasn't settled, named honestly rather than quietly
worked around:

- **`rsvp_deadline` in merge fields.** `ApplicantColumns.cs` currently
  withholds `rsvp_deadline` from the applicant merge-field catalogue, with a
  comment explaining why: it's a `timestamptz` and nothing in the system
  knew the event's timezone, so rendering it would pick a timezone on the
  reader's behalf and could land a midnight deadline on the wrong calendar
  day for exactly the people it matters to. The comment says "when
  `applications.events` carries a timezone, this is the first column to
  reconsider." `EventZone.cs` has since done exactly that — it's what
  `MergeFields.cs` now uses to render the event's own dates in
  `America/New_York`, DST-aware, matching what the console and the public
  form already show. The original reason for withholding `rsvp_deadline` no
  longer holds; nobody has gone back and reconsidered the column.
- **Anonymous submissions and portal access.** A form can be answered
  without signing in, and `IAnonymousSubmissionStore.RecordAsync` says so
  of itself — "this write has no person, no event." That's correct for what
  anonymous forms are today (a survey, not an application), but it means
  someone who applies anonymously doesn't get a person row, a session, or
  any way to reach the hacker portal afterward. Whether anonymous applicants
  should get portal access at all, and if so how an identity gets attached
  to an answer that was deliberately recorded without one, is undecided —
  and will need a backfill for whoever has already submitted that way by
  the time it's answered.
