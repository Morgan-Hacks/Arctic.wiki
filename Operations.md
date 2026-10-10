# Operations

What to do when something is wrong, and the traps that have actually caught
people on this project. The runbooks themselves live in
[`docs/runbooks/`](https://github.com/Morgan-Hacks/Arctic/tree/main/docs/runbooks)
— this page indexes them and adds the things that don't fit a single
runbook: traps that cut across all of them, and how to check what's actually
running before you trust a merge.

## Runbooks

| Runbook | For |
|---|---|
| [Mail is not arriving](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/runbooks/mail-is-not-arriving.md) | Mail queues and sends with no error, but nothing reaches an inbox. Three unrelated causes — wrong AWS account, SES sandbox, missing region — produce the identical picture, and testing with a verified address hides all three. Ends with the one test that tells them apart: send a real link to an address that isn't verified. |
| [Nobody is receiving magic links](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/runbooks/nobody-is-receiving-magic-links.md) | The worst failure in the system, because every health check stays green while it happens. Walks `notify.messages` backward from "is anything queued" through "is lark running" through "is SES delivering" to find which stage actually stopped. |
| [Rolling back a bad deploy](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/runbooks/rolling-back-a-deploy.md) | Re-deploying an older image tag through the same `Deploy to Azure` workflow. Measured at about seven minutes. The thing to check first, every time: a rollback re-runs migrations, and that's safe going backward onto a newer schema but not safe if something in between dropped or renamed what the old code expects. |
| [Getting at the database](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/runbooks/database-access.md) | There's no jump box on purpose. Use Azure Cloud Shell, which the firewall already trusts. Covers the read-first discipline (a hand-written `UPDATE` bypasses the audit trail's actor attribution), the temp-firewall-rule procedure for the rare case Cloud Shell won't do, and how to test a restore without touching the live server. |
| [The first production deploy](https://github.com/Morgan-Hacks/Arctic/blob/main/docs/runbooks/first-production-deploy.md) | Rewritten as the checklist for standing up the *next* environment, since production's own first deploy is done. Covers the role-assignment, region-capacity, and region-parameter failures that cost that deploy three attempts — two of which can't happen again, one of which (image-pull propagation delay) still can. |

## Traps

These are real incidents on this project, not hypothetical hazards. Each one
cost real time, usually because the failure looked like something else —
a cancelled build that looked like nothing happened, a dead push that
produced no error, a code bug that was actually a cold start.

### Vercel's `ignoreCommand` can cancel a deploy that needed to ship

`src/portaladmin/vercel.json` and `src/portalforms/vercel.json` both carry:

```json
{ "ignoreCommand": "git diff HEAD^ HEAD --quiet . ../../libs" }
```

This skips the build when nothing in that app (or in `libs`, which every
frontend imports its palette from) changed in the last commit. That's
correct behavior for an unrelated merge — no reason to rebuild portaladmin
because portalweb changed.

It stops being correct the moment the only thing that changed is an
**environment variable**, set on the Vercel project rather than in a commit.
`API_ORIGIN` is read at build time, baked into the server bundle — not read
fresh on every request. Changing it in the dashboard changes nothing live
until the next build actually runs, and `ignoreCommand` has no idea an env
var changed, because nothing in the diff did. A deployment that shows
**Canceled** right after an env var change is this, every time: the build
you needed never ran.

The fix is to force one — a trivial commit, or a manual redeploy from the
Vercel dashboard — rather than waiting for the next unrelated code change to
drag the env var along with it.

### GitHub squash-merge drops a commit pushed after the merge

If a PR has already been squash-merged and you push one more commit to that
same branch, the squash already happened against the branch as it stood —
your new commit lands on a branch nobody is merging again. `main` doesn't
have it, GitHub doesn't complain, and your local branch still shows the
commit sitting right there, which is what makes this one so easy to miss:
everything about your own checkout says it shipped.

This happened twice in one day on this project. The tell is a change you're
confident you pushed simply not being present on `main` — check `git log
main` for the commit, not just `git log` on your own branch, and check it
against the PR's merge commit specifically rather than assuming "I pushed
after the merge" means "it's in."

### Azure OIDC subjects are exact strings, in two forms

GitHub Actions presents a federated-credential subject to Azure in two
different shapes depending on configuration — a readable form
(`repo:Owner/Repo:environment:Staging`) and a numeric-id form
(`repo:Owner@123/Repo@456:environment:Staging`). Azure trusts an exact string
match on `id-mh-deploy`'s federated credentials; whichever form GitHub
actually presents has to have a credential for that exact string, or the
sign-in step fails with `AADSTS700213` and nothing deploys.

Renaming the GitHub organization changes what GitHub presents without
changing what's registered on the Azure side, so a rename breaks every
deploy until a matching federated credential is added for the new subject.
`AADSTS700213` from `azure/login` is the signature — it means the subject
Azure received doesn't match anything on file, which is exactly what a stale
org name produces.

### Renaming a GitHub org breaks the Vercel link, silently

A Vercel project created against `OldOrg/Arctic` keeps pointing at that name
internally. Renaming the GitHub organization doesn't update it, and nothing
tells you — pushes to `main` or `staging` simply stop producing *any*
deployment. Not a failed one, not a cancelled one: no new deployment record
at all, which is the thing that makes this trap worse than the `ignoreCommand`
one above. There's no build log to read because there's no build.

The fix is to disconnect and reconnect the Git integration on each affected
Vercel project — there's no "update the owner name" setting, because Vercel
doesn't expose the link that way. After a GitHub org rename, check that
deployments are still happening at all before assuming silence means nothing
changed.

### `ScaledObjectCheckFailed: no triggers defined` is noise

Every container app in both environments logs this roughly every ten
minutes, since 2026-09-12. Container Apps creates a KEDA `ScaledObject` for
every app regardless of whether it has a scale rule, and most of these apps
don't — only `lark`, and only when `LARK_WARM_REPLICAS=0`. A `ScaledObject`
with no rule has no triggers to report on, so it says so, on a timer,
forever. It is not evidence anything is breaking and is not worth
investigating during an incident.

### Staging's cold start can fail a Next.js server action

With `WARM_REPLICAS=0`, the first request to atlas or harbor after an idle
spell takes about 22 seconds to come back. A Next.js server action calling
through to the API during that window can time out and surface a 503 to the
browser — which reads exactly like a bug in the action, not like a slow
backend, because the error arrives from the frontend's own server rather
than labeled as an upstream timeout. Before debugging the action itself on
staging, check whether the request landed during a cold start: a second
identical request right after the first one succeeding is the tell. This
doesn't happen on production, which never scales below one replica.

## How to tell what is actually deployed

A merge landing, or a workflow run going green, tells you a deploy was
*attempted* — not what's actually live. Check the live thing.

**Frontends** — load the actual page and read it, rather than trusting the
merge. `vercel ls <project>` gives the deployment history and its status;
a production push that got cancelled by the `ignoreCommand` trap above
still shows up there as `Canceled`, which a glance at the site alone won't
tell you if the previous build happened to look similar.

**Backends** — the image tag running right now, per service and per
environment:

```bash
az containerapp show -g rg-mh-staging -n ca-harbor-staging \
  --query "properties.template.containers[0].image" -o tsv
```

Swap `rg-mh-staging`/`ca-harbor-staging` for `rg-mh-prod`/`ca-harbor-prod` for
production, and `ca-harbor-*` for `ca-atlas-*` / `ca-lark-*` for the other two
services. The tag is a commit SHA — never `:latest` — so it's unambiguous
once you have it: `git log --oneline` tells you exactly what shipped.

`az containerapp revision list` goes one level further when the image tag
alone doesn't answer the question — for instance, whether an old revision is
still taking traffic alongside a new one:

```bash
az containerapp revision list -g rg-mh-staging -n ca-harbor-staging \
  --query "[].{name:name, active:properties.active, traffic:properties.trafficWeight, created:properties.createdTime}" \
  -o table
```

And the health endpoint, which answers from whatever revision is actually
serving traffic right now, independent of what any dashboard claims:

```bash
curl -s "https://$(az containerapp show -g rg-mh-staging -n ca-harbor-staging \
  --query properties.configuration.ingress.fqdn -o tsv)/api/health"
```

## See also

- [Environments and Deploys](Environments-and-Deploys) — what exists, where, and how a change ships in the first place
