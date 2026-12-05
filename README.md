# My Open Artifacts deployment

This repository deploys your own [Open Artifacts](https://github.com/openartifactsai/open-artifacts) instance to your
Cloudflare account. It holds your configuration (`deployment.yaml`) and three short workflows. The deployment itself
is done by the
[Open Artifacts deployment kit](https://github.com/openartifactsai/open-artifacts-self-hosted-deployment-template),
which the workflows call pinned to one commit. You don't maintain the kit's code here.

**Status:** the kit has been checked offline and on GitHub Actions, but has not yet deployed to a real Cloudflare
account. Read the kit's README before relying on it.

## Set up

You need a Cloudflare account on Workers Paid with a workers.dev subdomain, a domain used for nothing else (added to
that account as an active zone), and a Pulumi Cloud account. Details:
[prerequisites](https://github.com/openartifactsai/open-artifacts-self-hosted-deployment-template#prerequisites).

1. Click **Use this template** and create your repository (private is fine).
2. Edit `deployment.yaml`: set `domains.content.zone` to your dedicated zone and review `settings`. Commit.
3. In *Settings > Environments*, create an environment named `production`, restrict it to the `main` branch, and add
   the [Variables and Secrets](https://github.com/openartifactsai/open-artifacts-self-hosted-deployment-template#github-variables-and-secrets)
   (`CLOUDFLARE_ACCOUNT_ID`, `PULUMI_STACK`; `CLOUDFLARE_API_TOKEN`, `PULUMI_ACCESS_TOKEN`, `OA_SIGNING_KEYS`,
   `OA_OWNER_KEY`, optional `OA_AUTH`).
4. *Actions > Deploy > Run workflow*, with **initialize_stack** checked. This first run creates the Pulumi stack.
5. The run summary shows your app URL. Sign in at `<app URL>/auth/sign-in` with your owner key.

Leave **initialize_stack** unchecked on later runs. Run **Preview** to see what a deploy would change.

## Day to day

- **Upgrade Open Artifacts:** set `application.version` and `application.commit` in `deployment.yaml` to a newer
  release and the commit its tag points at, then run Preview and Deploy. Find the commit with
  `git ls-remote https://github.com/openartifactsai/open-artifacts refs/tags/vX.Y.Z 'refs/tags/vX.Y.Z^{}'` (for an
  annotated tag, the `^{}` line). Read
  [upgrades and rollbacks](https://github.com/openartifactsai/open-artifacts-self-hosted-deployment-template/blob/main/docs/upgrades.md)
  first.
- **Update the kit:** Dependabot opens a pull request that changes the kit's commit SHA in the three workflows. Read
  the kit's release notes, merge, then run Preview and Deploy. Always pin a SHA, never a branch: the kit runs with
  your credentials.
- **Sign-in with GitHub or OIDC, troubleshooting, recovery:** see the
  [kit's README](https://github.com/openartifactsai/open-artifacts-self-hosted-deployment-template#readme).

## License

Apache License 2.0. See [LICENSE](LICENSE).
