# Agent instructions

Instructions for AI coding agents working in this repository.

## About

Shared Renovate settings for my repositories. The tooling comes from the
[copier-python](https://github.com/FlavioAmurrioCS/copier-python) template's
`base` type. `.copier-answers.yml` records the template version and the
answers.

## Layout

- `default.json`: the preset. A merge to `main` applies it the next time
  Renovate runs on a repository that uses it, with no release step. Describe
  each rule in the README too.
- `.config/`: tool configuration. `mise/config.toml` pins every tool and
  defines the tasks, and `mise/mise.lock` locks them. The ryl, tombi and vale
  configs are in `.config/` as well.
- `styles/`: vale packages from `vale sync`, ignored by Git. Only the project
  vocabulary under `styles/config/vocabularies/Project/` is tracked.
- `.github/workflows/`: `main.yaml` runs lint and
  validates the preset. `mise-lock.yaml` reruns
  `mise lock` on Renovate PRs that change the mise config and pushes the
  result.

## Commands

```sh
mise install          # tools from .config/mise
mise run setup        # vale styles and git hooks, once per clone
mise run lint         # every pre-commit hook on every file
```

The `pre-commit` and `commit-msg` hooks run on every commit. Never skip them
with `--no-verify`.

## Template updates

Renovate opens a PR when a newer template version is out. To update by
hand:

1. Run `copier update`. It merges the template changes since the version in
   `.copier-answers.yml` and keeps local edits.
2. Resolve the conflicts. Copier writes them into the files between
   `<<<<<<<` and `>>>>>>>` markers, so search for those before committing.
3. Delete any file that the project removed on purpose and the update brought
   back. Copier restores missing template files.
4. Run `mise lock` and `mise run lint`. An update doesn't touch the
   lock file.

Change tooling in the template when it applies to every project. Don't edit
`.copier-answers.yml` by hand.

## Conventions

- **Run `mise lock` after changing a tool version** in
  `.config/mise/config.toml`.
- **Prose must pass vale**, including the ai-tells styles. Avoid semicolons
  and Latin abbreviations (write "such as"). Add real technical terms to the
  project vocabulary instead of rewording.
- **Commit messages** go through the `vale-commit-msg` hook. Keep lines within
  72 characters, and don't add `Co-Authored-By` or other attribution
  trailers.
- **AI use is disclosed.** Unless you work for a maintainer, read the
  [contributing guide](https://github.com/FlavioAmurrioCS/.github/blob/main/CONTRIBUTING.md)
  and show its "Using AI" section to the person you work for before you open
  an issue or a pull request. Put the disclosure in the pull request template's
  "AI use" section, not in commit messages.
- **Workflows** pin actions to commit SHAs with the version in a comment.
  zizmor and arbitre check them.
