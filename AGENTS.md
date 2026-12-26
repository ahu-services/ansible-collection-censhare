# ahu_services.censhare: Ansible collection

Rules for people and agents. What the roles do: [README.md](README.md).

## Hard rules

- **This repository is public.** No customer names, host names, addresses, asset counts or ticket texts, neither
  in files nor in commits, branch names, pull requests or the changelog. Describe the case in general terms.
- **A tag `v*` publishes to Ansible Galaxy, and a published version cannot be replaced.** Set one only after an
  explicit go for that version.
- **Check mode changes nothing.** `check_mode: false` only on tasks that read. A command that orders, writes,
  starts or registers something is skipped with `--check`, handlers included.
- **Keep it simple.** Plain tasks and variables. No nested loops, no templating that has to be decoded, no
  switch for a case nobody has.
- **The collection holds the standard, inventories hold the differences.** A value that is right for everyone
  becomes a default. A value for one environment stays in its inventory.
- **No secrets,** neither in files nor in the output. Every task you add or change that handles passwords, tokens
  or keys sets `no_log`. For `template` and `copy`, `diff: false` is enough and keeps the error messages;
  `yum_repository` ignores it. Example values are visibly examples.
- **censhare Server is never restarted by a role.** Say in the changelog when a change needs a restart.

## Changes

- Different environments use every role. A changed default, a renamed variable or a new restart reaches all of
  them with the next update: name it in the changelog, with its effect.
- Targets are Enterprise Linux. Version 1.6 and later need ansible-core 2.19, which no longer supports Python 3.6
  on the target. Fixes for EL8 with Python 3.6 go into a 1.2.x release, branched from the tag `v1.2.0`. That
  branch is not merged into `main`.
- New variables get a default with a comment in `defaults/main.yml` and a line in the README of the role.
- Run `pre-commit run --all-files` before every push (ansible-lint and `ansible-test sanity`). There are no
  integration tests, so say on which system a change was really run, in general terms.
- Documentation, comments and commits in English, conventional commits, one topic per pull request.

## Release

1. Raise `version` in `censhare/galaxy.yml` and add the section to `censhare/CHANGELOG.md`.
2. Update the default versions named in `README.md` and `censhare/README.md`.
3. Merge into `main` with green checks.
4. Ask for the go, then set the tag `v<version>` on the merged commit. The workflow publishes it.

## Where to read

| Topic | File |
|---|---|
| Roles, requirements, example playbook | [README.md](README.md) |
| Variables of a role | `censhare/roles/<role>/README.md` and `defaults/main.yml` |
| What changed in which version | [censhare/CHANGELOG.md](censhare/CHANGELOG.md) |
