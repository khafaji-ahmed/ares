# CI/CD for this fork

Upstream workflow files stay untouched; fork files are named `fork-*`.

| When | What runs |
|---|---|
| PR into `dev`, or "Run workflow" | `fork-dev.yml`: secret scan, analyze, tests (docs-only: nothing) |
| PR into `main`, push to `main` | `pr-quality.yml`, `native-server.yml` |
| Tag `fork-vX.Y.Z-N` | `fork-release.yml`: GitHub Release with notes |

`release.yml` and `hermes-upstream-drift.yml` are disabled in the repository settings, not edited.

**Ship:** branch from `dev`, PR into `dev`, then PR `dev` into `main`. Nothing deploys.

**Release:** wait for `main` to be green, then
`git tag fork-vX.Y.Z-1 origin/main && git push origin fork-vX.Y.Z-1`
(X.Y.Z is the version in `pubspec.yaml`; raise the last number for another release of the same version).
Installable builds are made and signed on your own machine.

**Never** push upstream `v*` tags or use `git push --tags`: `v*` belongs to `release.yml`.

**Roll back:** revert through a PR. Delete a bad GitHub Release and publish the next number.

**Update from upstream:** branch from `dev`, `git merge upstream/main`, open the PRs above.
New fork strings must be added to every `lib/l10n/*.arb`.

**Variables and secrets:** none.
