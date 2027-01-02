# renovate-config

[![Tests](https://github.com/FlavioAmurrioCS/renovate-config/actions/workflows/main.yaml/badge.svg?branch=main)](https://github.com/FlavioAmurrioCS/renovate-config/actions/workflows/main.yaml?query=branch%3Amain)

Shared [Renovate](https://docs.renovatebot.com/) settings for my repositories.

## Usage

Add this to `.github/renovate.json` in a repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>FlavioAmurrioCS/renovate-config"]
}
```

Settings in that file override the shared ones.

## What it sets

- Starts from Renovate's recommended settings.
- Pins GitHub Actions to commit hashes.
- Updates pre-commit hooks, which Renovate skips by default.
- Waits 7 days after a release before updating to it, or 2 days for my own
  repositories' releases. A change that goes through several of them would
  otherwise wait 7 days at each step. Keep it above 1 day, since `mise lock`
  can't lock a `pypi:` tool released in the last 24 hours. The rule lists my
  PyPI packages by name, so add each one that a repository installs with
  `pypi:`.
- Refreshes lockfiles regularly.
- Merges minor, patch, pin and digest updates, and lockfile refreshes, once
  the required checks pass. That includes minor updates to 0.x versions, such
  as a copier-python template release, even though SemVer allows breaking
  changes there. Major updates wait for a review.
- Titles the PRs that update the
  [copier-python](https://github.com/FlavioAmurrioCS/copier-python) template
  with the template's name, such as `Update copier-python template to v0.2.2`.
- Puts the [system-hooks](https://github.com/FlavioAmurrioCS/system-hooks)
  updates for mise and for its pre-commit hook in one PR, since the hook
  must run the version that mise installs.

Automerge uses GitHub's auto-merge, so turn on "Allow auto-merge" in the
repository settings. If the default branch requires a review, install the
[renovate-approve](https://github.com/apps/renovate-approve) app on the
repository. It approves only the Renovate PRs that are set to automerge.

Changes to `default.json` on the default branch apply the next time
Renovate runs on a repository that uses it.

## Development

`.config/mise/config.toml` pins the tools.

```sh
mise install
mise run setup  # sync vale styles, install the git hooks
mise run lint   # every pre-commit hook on every file
```

CI also runs Renovate's config validator on `default.json`. The setup comes from
the `base` type of the
[copier-python](https://github.com/FlavioAmurrioCS/copier-python) template.
