# Environments and deploys

This page is the map: what exists, where it runs, and how a change gets from
a pull request to a live environment. The mechanics of the Azure side are
written up in [`deploy/azure/README.md`](https://github.com/Morgan-Hacks/Arctic/blob/main/deploy/azure/README.md)
and are not repeated here. The mechanics of the Vercel side — `vercel.json`,
Ignored Build Steps, domain attachment, environment variables — are written
up in [`docs/architecture/deployments.md`](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/architecture/deployments.md).
Read this page first for the shape of the thing, then one of those two for
the detail.

## What exists

Six services, two platforms.

| Service | Runs on | What it is |
|---|---|---|
| portalweb | Vercel | public site and the gated hacker portal |
| portaladmin | Vercel | organizer console |
| portalforms | Vercel | the public application form |
| harbor | Azure Container Apps | the gateway — the only backend thing published |
| atlas | Azure Container Apps | the API, internal ingress only |
| lark | Azure Container Apps | the mail worker, no ingress at all |

Everything in a browser talks to a Vercel hostname. The frontends proxy
`/api/*` to harbor server-side; nothing in a browser ever holds an Azure
hostname.

### Hostnames

| Hostname | Serves |
|---|---|
| `morganhacks.com` / `www.morganhacks.com` | portalweb (production) — the apex 308s to `www` |
| `admin.morganhacks.com` | portaladmin (production) |
| `forms.morganhacks.com` | portalforms (production) |
| `main-stg.morganhacks.com` | portalweb (staging branch) |
| `admin-stg.morganhacks.com` | portaladmin (staging branch) |
| `forms-stg.morganhacks.com` | portalforms (staging branch) |

There is no `main.morganhacks.com` — the public site's staging subdomain is
`main-stg`, named after the frontend rather than after "production."

### Azure resource groups

| Resource group | Region | Holds |
|---|---|---|
| `rg-mh-shared` | `centralus` | the container registry (`crmharctic`), and `id-mh-deploy` — the managed identity GitHub Actions authenticates as |
| `rg-mh-staging` | `centralus` | staging's Postgres, apps environment, and the three services |
| `rg-mh-prod` | `eastus2` | the same shape, suffixed `-prod` |

**Why production is in a different region from everything else.** Vercel
serves this project from `iad1`, in northern Virginia, and every API call
from a frontend is relayed through that rewrite — so wherever the frontend's
server runs is effectively where the API call originates. `centralus` is
Iowa: a cross-country round trip on every single request. `eastus2` is the
same metro as `iad1`, so production's move removes that hop. Staging has no
equivalent reason to move and stays where it started.

**Why the registry didn't move with it.** `crmharctic` is shared across every
environment, and a resource cannot change region — moving it means standing
up a second registry under a new name and repointing every environment at it,
not flipping a parameter. That split is exactly why `main.bicep` takes
`location` and `sharedLocation` as two separate parameters: conflating them
is what broke production's first deploy at the registry stage. See
`deploy/azure/naming.md` for the longer version and
[the first production deploy](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/runbooks/first-production-deploy.md)
for what that failure looked like.

## How a change reaches staging

Staging updates automatically, on every merge to `main`, in two independent
paths that happen to run in parallel:

```
merge to main
     │
     ├──▶ mirror-staging.yml force-pushes main onto the staging branch
     │         │
     │         └──▶ Vercel builds portalweb, portaladmin, portalforms
     │                 from the staging branch → the three *-stg domains
     │
     └──▶ deploy-azure.yml, if the push touched
             src/atlas/**, src/harbor/**, src/lark/**, libs/**, or deploy/azure/**
                   │
                   └──▶ deploys harbor, atlas, lark to rg-mh-staging
```

The `staging` branch is never a place work lives — nothing is committed to it
and nothing is ever merged into it. `mirror-staging.yml` overwrites it with
`main` on every push, by force, specifically so there's nothing on it worth
keeping. It's a mirror, not a branch.

The Azure side only deploys when the push actually touched backend code or
infrastructure. A frontend-only change (say, a portalweb component) does not
trigger `deploy-azure.yml` at all — it only moves through the Vercel path
above.

## How a change reaches production

Never automatically. `deploy-azure.yml` deploys production only on
`workflow_dispatch` with `environment=production`, and that dispatch runs
against the GitHub `Production` environment, which requires a reviewer to
approve before the job proceeds. Merging a pull request is not a decision to
ship to production — promoting is a separate, deliberate action somebody
takes.

The frontends follow a similar split in spirit but a different mechanism:
Vercel's production branch is `main` itself, so pushing to `main` does build
and deploy the production frontends immediately. There's no approval gate on
that side — the gate that exists is the Ignored Build Step, and whether it
actually runs is the subject of the first trap below.

## The five stages of a backend deploy

`deploy/azure/deploy.sh` runs every deploy, in CI or by hand, in a fixed
order: **Registry, Images, Platform, Migrations, Services.** The registry has
to exist before anything can push to it; the platform (Postgres, the apps
environment, the migration job) has to exist before migrations can run
against it; and services are only updated after migrations succeed — never
before, never at the same time. That ordering is the one thing Bicep itself
can't express, which is why it's a script wrapped around `az deployment sub
create` rather than a single template. The full reasoning for each stage,
and what a `--apply <tag>` rollback changes about it, is in
`deploy/azure/README.md`.

## Scale: who stays warm and who doesn't

| | `WARM_REPLICAS` | Effect |
|---|---|---|
| Staging | `0` | atlas and harbor scale to zero when idle; a request after idle pays a cold start of roughly 22 seconds |
| Production | default (`1`) | atlas and harbor never scale below one replica |

Staging sleeping is a deliberate cost trade: nobody is waiting on staging the
way an applicant on a deadline is waiting on production, so production stays
warm and staging doesn't.

`lark` — the mail worker — is a separate question, because it has no ingress
of its own. Nothing would ever wake a sleeping worker just by trying to reach
it, the way a request wakes harbor. `LARK_WARM_REPLICAS=0` is only safe
because `apps.bicep` pairs it with a KEDA scale rule that polls Postgres and
wakes a replica when a message is actually due to send. Without that rule, a
worker scaled to zero is a queue that silently stops sending while every
dashboard still reads green. Production does not set this — an idle mail
worker overnight is cheap, and the asymmetry (atlas/harbor cold-start fine,
lark needs the KEDA rule to cold-start at all) is why it's called out
separately rather than folded into `WARM_REPLICAS`.

## See also

- [`deploy/azure/README.md`](https://github.com/Morgan-Hacks/Arctic/blob/main/deploy/azure/README.md) — the Azure mechanics: OIDC, the two-pass deploy, pulling images, rollbacks
- [`docs/architecture/deployments.md`](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/architecture/deployments.md) — the Vercel mechanics: `vercel.json`, Ignored Build Steps, domains, environment variables
- [Operations](Operations) — what to do when a deploy or an environment is misbehaving
