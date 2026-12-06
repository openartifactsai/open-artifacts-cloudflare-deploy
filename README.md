# My Open Artifacts deployment

This repository deploys your own [Open Artifacts](https://github.com/openartifactsai/open-artifacts) instance to your
Cloudflare account. It holds your configuration (`deployment.yaml`) and three short workflows. The deployment itself
is done by the [Open Artifacts deployment kit](https://github.com/openartifactsai/open-artifacts-deploy-kit), which
the workflows call pinned to one commit. You don't maintain the kit's code here.

**Status:** the kit has been checked offline and on GitHub Actions, but has not yet deployed to a real Cloudflare
account. Read the kit's README before relying on it.

## Quick start

Each step ends with what you should see. If a step does not match, stop there: [If something fails](#if-something-fails)
says where to look. Nothing in this repository deletes data, and every workflow can be run again.

### Before you start

- A Cloudflare account, with a **workers.dev subdomain** (open *Workers & Pages* in the dashboard once and pick one),
  unless the app gets a host name of its own (`domains.app`, see step 2).
  The free Workers plan is enough to start; if you see **Error 1102** (a request needed more than its 10 ms of CPU),
  move the account to Workers Paid (USD 5 a month). Details: [plan limits](https://github.com/openartifactsai/open-artifacts-deploy-kit#prerequisites).
- A **domain used for nothing else**, added to that account as an **active** zone, with no DNS records below its apex
  (records at the apex, such as MX, are fine). For a test, a cheap spare domain is best.
- A **Pulumi Cloud** account. The free individual plan is enough; on it, your stack name starts with your Pulumi user
  name.

Details: [prerequisites](https://github.com/openartifactsai/open-artifacts-deploy-kit#prerequisites).

### 1. Create your repository

Click **Use this template**, and create your repository (private is fine). Open its *Actions* tab.

**Expect:** a **Validate** run for the first commit, green. It checks `deployment.yaml` with the kit, which proves
your repository can reach the kit. The placeholder zone is allowed at this point.

### 2. Set your domains

Edit `deployment.yaml`: set `domains.content` to your dedicated zone, and read `settings`. Make the change in a pull
request.

The app is on workers.dev unless you set `domains.app` to a host name of your own, such as `artifacts.example.com`. It
must be on a zone of the same Cloudflare account and on another domain than the content zone, and the name itself must
have no A, AAAA or CNAME record. Give the Cloudflare token Zone: Read, DNS: Read and Workers Routes: Edit on that zone.
The deploy adds a Custom Domain and turns workers.dev off. Its certificate can take about five minutes.

**Expect:** Validate green on the pull request. Merge it.

### 3. Add the Variables and Secrets

Where they go depends on the repository:

- **Public repository, or private on GitHub Pro, Team or Enterprise:** in *Settings > Environments*, create an
  environment named `production`. Under *Deployment branches*, allow only `main`. Add them there.
- **Private repository on GitHub Free:** environment secrets are not available. Add them in *Settings > Secrets and
  variables > Actions* as repository Variables and Secrets. This is how the first live deploy ran (2026-12-06).

Add:

| Kind | Name | Value |
| --- | --- | --- |
| Variable | `CLOUDFLARE_ACCOUNT_ID` | Cloudflare dashboard, *Account home*, Account ID |
| Variable | `PULUMI_STACK` | `<your Pulumi organization>/open-artifacts/production`. A new Pulumi Cloud account comes with an organization, often named after your email and ending in `-org`; copy its name from the organization switcher |
| Secret | `CLOUDFLARE_API_TOKEN` | A custom token with the [permissions in the kit's README](https://github.com/openartifactsai/open-artifacts-deploy-kit#cloudflare-api-token) |
| Secret | `PULUMI_ACCESS_TOKEN` | Pulumi Cloud: open the account menu at the bottom left, *Personal access tokens* (or search "personal access token" in the sidebar), create one with an expiry |
| Secret | `OA_SIGNING_KEYS` | Output of `openssl rand -base64 48 \| tr -d '\n=+/'` |
| Secret | `OA_OWNER_KEY` | Output of `openssl rand -base64 32 \| tr -d '\n=+/'`; keep a copy, you sign in with it |

Keep a copy of both generated keys outside GitHub: GitHub Secrets cannot be read back.

The Deploy and Preview workflows pass each secret to the kit by name. Keep it that way: `secrets: inherit` does not
reach the kit, which lives in another organization, and the deploy then stops with "These secrets reached the kit
empty".

### 4. Deploy

*Actions > Deploy > Run workflow*, with **initialize_stack** checked (this first time only).

**Expect:**

- **Build release** (no secrets) builds the pinned Open Artifacts release.
- **Deploy** runs the rest. Its summary shows a **Plan check** table with 7 `create` rows (the Pulumi stack, the D1
  database, the Worker, its workers.dev address, the cron trigger, the DNS record and the route; one more, the Custom
  Domain, with `domains.app`) and "No destructive or unsafe change found."
- The smoke test passes four checks: app health, content origin reaches the Worker, content origin does not serve the
  app, sign-in page. With `domains.app`, a fifth: workers.dev no longer serves the app.
- The summary ends with your **App URL**: `https://open-artifacts.<your-subdomain>.workers.dev`, or
  `https://<domains.app>`.

A smoke test that fails right after the first deploy is often a new DNS name that is not answering yet: wait a few
minutes and run Deploy again (without **initialize_stack**).

### 5. Sign in

Open `<App URL>/auth/sign-in` and enter your owner key, or open `<App URL>/auth/sign-in#key=<owner key>`.

**Expect:** you are signed in, as the site's administrator.

## Verify your deployment

The smoke test only proves that the site answers. These checks cover what it does not:

| Check | How | Expect |
| --- | --- | --- |
| Health | Open `<App URL>/__open-artifacts/health` | `{"openArtifacts":1,"version":"…"}` with the version in `deployment.yaml` |
| Artifacts are stored | On the home page, **New artifact**, make a document, edit it, reload | The edit is still there |
| Artifacts are isolated | Open the artifact | Its page is served from `https://<id>.<your zone>`, not from the App URL |
| The zone serves only artifacts | Open `https://anything.<your zone>/` | An error, not the app's home page |
| Sharing | Share the artifact by link; open the link in a private window | It opens, with the role you chose |
| Public access is off | Try to set the artifact's general access to public | Refused (`settings.publicAccess: false`) |
| No CPU errors | Repeat the checks above with a larger artifact | No **Error 1102**. If one appears, note the action and report it |
| Deploys are repeatable | Run **Preview**, then **Deploy**, then **Preview** again | First Preview: one `update` of the Worker, everything else `same` (expected once). Last Preview: only `same` |

Optional, to see the guardrails work: on `main`, change `cloudflare.databaseName`, run **Preview**, then revert the
change. **Expect:** the preview fails on the protected database and the plan check says **Refused**. A Deploy of that
change would be refused the same way.

## If something fails

- The failed step's log names the cause. The kit's
  [troubleshooting table](https://github.com/openartifactsai/open-artifacts-deploy-kit#troubleshooting) lists the common messages,
  and [recovery](https://github.com/openartifactsai/open-artifacts-deploy-kit/blob/main/docs/recovery.md) what to do after a failed deploy.
- A failed run never deletes or replaces the database or the Worker: both are protected, and the plan check refuses
  deletes and replacements. Fix the cause and run the workflow again.

## Remove a test deployment

The kit does not delete deployments, on purpose: deleting the Worker deletes every artifact, and deleting the
database deletes the catalog. To remove a deployment you no longer need:

1. In the Cloudflare dashboard, delete the Worker, the D1 database, the `*.<your zone>` DNS record and the
   `*.<your zone>/*` route (and, with `domains.app`, the Worker's Custom Domain).
2. Remove the stack from Pulumi Cloud: `pulumi stack rm <PULUMI_STACK> --force` with the Pulumi CLI, logged in.
3. Revoke the Cloudflare and Pulumi tokens, and delete the Variables and Secrets (or the `production` environment).

This procedure has not been run yet.

## Report what you found

The kit has not yet been confirmed on a real account by its maintainers. If you ran these steps, open an
[issue on the kit](https://github.com/openartifactsai/open-artifacts-deploy-kit/issues) with the run URLs and which checks passed or failed.

## Day to day

- **Upgrade Open Artifacts:** set `application.version` in `deployment.yaml` to a newer release tag, then run
  Preview and Deploy. If you pinned `application.commit`, set it to the commit the new tag points at:
  `git ls-remote https://github.com/openartifactsai/open-artifacts refs/tags/vX.Y.Z 'refs/tags/vX.Y.Z^{}'` (for an
  annotated tag, the `^{}` line). Read
  [upgrades and rollbacks](https://github.com/openartifactsai/open-artifacts-deploy-kit/blob/main/docs/upgrades.md)
  first.
- **Update the kit:** Dependabot opens a pull request that changes the kit's commit SHA in the three workflows. Read
  the kit's release notes, merge, then run Preview and Deploy. Always pin a SHA, never a branch: the kit runs with
  your credentials.
- **Sign-in with GitHub or OIDC, troubleshooting, recovery:** see the
  [kit's README](https://github.com/openartifactsai/open-artifacts-deploy-kit#readme).

## License

Apache License 2.0. See [LICENSE](LICENSE).
