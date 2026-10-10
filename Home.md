# Arctic

Arctic is the application and review platform for **MorganHacks**, Morgan
State University's hackathon. Applicants apply through it, organizers review
and decide through it, and every email the event sends — sign-in links,
decisions, broadcasts — goes out through it. One Postgres database underneath,
six services deployed around it.

This wiki is for orientation, history and reasoning — the things a newcomer or
a future maintainer needs that don't belong beside the code. The documentation
that belongs beside the code (setup steps, exact commands, the architecture
decision records) lives in the repository itself; this page links out to it
rather than repeating it.

## The six services

| Service | Runs on | What it does |
|---|---|---|
| [`atlas`](https://github.com/Morgan-Hacks/Arctic/tree/main/src/atlas) | Azure Container Apps | The API. Applications, forms, people, templates, campaigns, audit. Internal ingress only — nothing reaches it except through harbor. |
| [`harbor`](https://github.com/Morgan-Hacks/Arctic/tree/main/src/harbor) | Azure Container Apps | The gateway. The only backend exposed to the internet. Strips the `/api` prefix, strips any identity header a caller sent itself, and forwards to atlas. |
| [`lark`](https://github.com/Morgan-Hacks/Arctic/tree/main/src/lark) | Azure Container Apps | The mail worker. No ingress — it polls a Postgres queue and sends through AWS SES. |
| [`portaladmin`](https://github.com/Morgan-Hacks/Arctic/tree/main/src/portaladmin) | Vercel | The organizer console. A separate deployment from portalweb because it holds PII export and mass-email triggers — a different threat model. |
| [`portalweb`](https://github.com/Morgan-Hacks/Arctic/tree/main/src/portalweb) | Vercel | The public site and the gated hacker portal. Same person, same session, same brand, so the portal lives inside this app rather than as its own deployment. |
| [`portalforms`](https://github.com/Morgan-Hacks/Arctic/tree/main/src/portalforms) | Vercel | The public form, one per code. No session, no auth — the code in the URL is the whole permission, which is also why it's its own deployment. |

Alongside them, `MorganHacks.Migrations` is the schema's only owner and runs
as a Container Apps job before the other services update — never the other
way around.

## Start here

**I want to run it locally** — [`docs/set-up.md`](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/set-up.md).
Clone, run `deploy/local/dev.sh you@morgan.edu`, and you have a signed-in
organizer console in under thirty minutes.

**I want to understand the architecture** — see [Architecture](Architecture) for how the
pieces fit together and why they're shaped this way, and [Decisions](Decisions) for the
calls that were made once and are not being re-litigated.

**Something is broken** — see [Operations](Operations) for how the system behaves day to
day, and [`docs/runbooks/`](https://github.com/Morgan-Hacks/Arctic/tree/main/docs/runbooks)
for step-by-step fixes to specific failures (mail not arriving, magic links not
arriving, rolling back a deploy, and more).

**I want to deploy** — [`deploy/azure/README.md`](https://github.com/Morgan-Hacks/Arctic/blob/main/deploy/azure/README.md)
covers the backend (Bicep, Azure Container Apps); [Environments and Deploys](Environments-and-Deploys)
covers how all six services move from a branch to a live URL, frontend and
backend together.

## Where else to go

- [Architecture](Architecture) — how the services fit together, and the reasoning behind the shape
- [Decisions](Decisions) — choices made once, written down so they aren't re-argued
- [Environments and Deploys](Environments-and-Deploys) — branches, environments, domains, what ships where
- [Operations](Operations) — running the system day to day, cost, and what to watch
- [Security](Security) — the threat model and what's deliberately not built yet
- [Roadmap](Roadmap) — what's planned and not yet built
- [Glossary](Glossary) — the vocabulary, so a PR title or a log line makes sense

## Current status

Production and staging are both live on Azure Container Apps. The hacker
portal (`/portal` on portalweb) is **off in production** and **on in
staging** — organizers are rehearsing it on staging before it opens to
applicants.
