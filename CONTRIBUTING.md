# Contributing

Contributions to this project are welcomed and encouraged.

## Workflow

1. Fork the repository.
2. Create a branch for your feature or bugfix:

   ```bash
   git checkout -b your-feature-name
   ```

3. Make your changes, add a [changelog](#changelog) entry, and open a pull request.

## Rules

- **DCO sign-off**: the DCO check is enabled, so sign off every commit with `git commit -s -m "..."`.
- **License header**: every YAML, shell, and Jinja2 file starts with the Apache-2.0 header. Run `make check-license-header`.
- **Trailing spaces**: `.j2` templates have no trailing spaces. Run `make check-trailing-spaces`.

## Updating role documentation

Role READMEs and role defaults are automatically generated from `meta/argument_specs.yaml`. When you add a new role task entry point or introduce variables for an existing entry point, update that role's `argument_specs.yaml` and then run these checks in order. Regenerate the docs only when all of them pass:

```shell
make check-argument-specs
make check-trailing-spaces
make check-license-header
make generate-roles-docs
```

## Changelog

[`CHANGELOG.md`](CHANGELOG.md) follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Every pull request with a user-facing change adds one line under `## [Unreleased]`, in the matching section:

- `Added` for new features, roles, variables, or inventories.
- `Changed` for changes to existing behavior, including component version bumps.
- `Deprecated` for features that will be removed.
- `Removed` for removed features or variables.
- `Fixed` for bug fixes.
- `Security` for vulnerability fixes.

Create the section if it is not there yet. Write the line for users, not reviewers: say what changed and what they must do, and end it with a link to the pull request, for example `([#123](https://github.com/Chaguar/ansible-collection/pull/123))`. Use a full link: GitHub does not turn a bare `#123` into a link inside Markdown files.

Start the line with `**Breaking:**` when users must act to upgrade, for example when a variable is renamed or data must be migrated or wiped. Say what to do, and say clearly when a step deletes data.

Changes with no user impact (CI, typos, internal refactors) need no entry.

## Releasing

Maintainers release a new version as follows:

1. Bump `version` in [`galaxy.yml`](galaxy.yml).
2. In `CHANGELOG.md`, rename `## [Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD`, add a new empty `## [Unreleased]` above it, and update the compare links at the bottom of the file.
3. Merge these changes to `main`.
4. Push the tag `X.Y.Z` on that commit. The [publish workflow](.github/workflows/publish.yaml) builds the collection, attaches it to the GitHub release, and publishes it to Ansible Galaxy.
