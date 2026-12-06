# Publishing

The packages are released with [Changesets](https://github.com/changesets/changesets) and published to npm through [trusted publishing](https://docs.npmjs.com/trusted-publishers) (OIDC); there is no `NPM_TOKEN`.

## Flow

1. Each change that needs one carries a changeset (see [CONTRIBUTING.md](CONTRIBUTING.md#changesets)).
2. On `trunk`, the [Release workflow](../.github/workflows/release.yml) opens or updates the `chore: version packages` PR (the `changeset:version` task).
3. Merging it runs the `publish` job in the protected `release` environment. It runs `vp run release`: every package's build, then `vp pm publish -r --access public --no-git-checks -- --ignore-scripts` (pnpm, which rewrites `catalog:` / `workspace:` specifiers, applies `publishConfig`, skips any version already on npm and publishes in dependency order), then `changeset git-tag`, whose tags the Changesets action pushes and turns into GitHub releases. A failed publish stops before tagging. There is no publish script, and the release path calls neither `npm` nor `pnpm` directly.

`vp run release:dry-run` builds and shows what would be published, without publishing or tagging.

Every action in the workflow is pinned to a full commit SHA. The release jobs install with `--ignore-scripts`, so no dependency lifecycle script runs where `id-token: write` is held. pnpm adds provenance itself; don't pass `--provenance`.

## One-time setup (owner)

- **Settings → Actions → General**: allow GitHub Actions to create and approve pull requests.
- **Settings → Environments → `release`**: deployments limited to `trunk`; no required reviewers (merging the version PR is the approval).
- **npmjs.com**: trusted publishing for each package (GitHub Actions, `thomasfosterau/effect-loco`, workflow `release.yml`, environment `release`). A package that doesn't exist on npm yet needs a first publish by hand before a trusted publisher can be attached: from a clean `trunk`, `vp install --frozen-lockfile`, `vp run release:dry-run`, then `vp run release`, then `git push origin --tags`.
- **Rulesets on `trunk`**: require pull requests and the `CI (node lts)` and `CI (node latest)` checks.
