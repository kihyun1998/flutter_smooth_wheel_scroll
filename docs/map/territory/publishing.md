# Publishing

## What it is

Shipping the package to pub.dev: the manifest and SDK floor, what goes into
the archive, the public docs a consumer reads (README, CHANGELOG, LICENSE),
versioning, and dependency updates. A release is a `Prepare x.y.z` commit
merged through a `chore/release-*` pull request, then published by pushing
a `v<version>` tag.

## Governing decisions

**None.** No decision record exists.

## Design model

- **The floor is inherited downstream.** The packages in
  [Adoption](../../adoption.md) depend on this one, so its SDK floor and
  dependency constraints are the lowest they can resolve.
- **`.pubignore` replaces `.gitignore`**, so it repeats the git ignores that
  can appear on disk, then adds the repository-only files (`docs/`,
  `CLAUDE.md`).
- **`.github/` stays out of the archive without a `.pubignore` line**:
  `flutter pub publish --dry-run` lists no `.github/`.
- **Dependabot watches the root pub constraints weekly**, with
  `increase-if-necessary` and the `needs-triage` label. The root commits no
  lockfile, so a PR opens only when a release falls outside the caret; at
  `0.x` every minor release does, and each such PR is a floor decision for
  consumers rather than a chore, so root PRs stay one per dependency. The
  only non-SDK dependency is dev `flutter_lints`. A run with every dependency
  inside its caret succeeds and opens nothing, so no PR is the healthy state;
  the run's status is under the repository's Dependabot jobs.
- **A release is a tag push.** Pushing `v<version>` runs
  `.github/workflows/publish.yml`, which calls `dart-lang/setup-dart`'s
  reusable publish workflow (`@v1`) in the GitHub environment `pub.dev`.
  pub.dev accepts it only because the package's Admin tab names this
  repository, the tag pattern `v{{version}}` and that environment, and it
  accepts automated publishing only from a tag push. So the tag goes on the
  commit to publish, and a hand `pub publish` before the tag makes the tag's
  run fail on a version that already exists. The workflow runs `pub publish
  --dry-run` before it publishes (dart.dev's *Automated publishing* page, read
  2026-12-10; the workflow's source at `v1`).
- **Root only, weekly**: the maintainer's call on #25, against the ticket's
  monthly interval and the siblings that also watch `/example`. Nothing ships
  from `example/`. No `github-actions` entry: it was left out while the
  repository had no workflow, and the publish workflow added since is not
  watched.

## Code

- `pubspec.yaml`, `.pubignore`, `.github/dependabot.yml`,
  `.github/workflows/publish.yml`, `CHANGELOG.md`,
  `README.md`, `LICENSE`, `lib/flutter_smooth_wheel_scroll.dart` (the export
  surface).

## Reference behaviour

**None.**

## Cross-cutting invariants

- [SDK floor](../invariant/sdk-floor.md) — the `environment` this manifest
  declares.

## Blast radius

- The packages in [Adoption](../../adoption.md) — a raised constraint here
  narrows their resolution.
- `example/` — ships in the archive, including `example/web/` and
  `example/windows/`; pub.dev's example tab reads `example/lib/main.dart` and
  `example/README.md`.

## Known holes / open

- No CI: nothing runs `flutter analyze`, the tests or the publish dry run on a
  pull request, so a Dependabot PR arrives with no gate.
- A release inside the caret reaches no PR: with no root lockfile, Dependabot
  has nothing to update until the caret is outgrown.
- How a release is cut is written down only as the commit and branch names
  and the tag that publishes it.
