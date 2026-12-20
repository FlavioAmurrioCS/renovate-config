# renovate-config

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
- Waits 7 days after a release before updating to it.
- Refreshes lockfiles regularly.

Changes to `default.json` on the default branch apply to every repository that uses it.
