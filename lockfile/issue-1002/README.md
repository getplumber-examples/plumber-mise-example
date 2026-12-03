# ISSUE-1002: lockfiles turned off

`mise.toml` sets `[settings] lockfile = false`. The `mise.lock` next to it is correct, so this directory produces ISSUE-1002 and nothing else.

## How it was made

```sh
cd lockfile/issue-1002
mise trust mise.toml
rm mise.lock
mise lock --platform linux-x64,macos-arm64
```

`mise.lock` is the untouched output. `mise lock` wrote it even with `lockfile = false`, but `mise install` would ignore it, so the setting is what Plumber reports.

## Plumber output

Run from the root of a clone of this repository, with Plumber built from getplumber/plumber#681 (`feature/254-mise-remote`, commit 8d1dcbe):

```sh
# Local: reads the mise files of the clone
plumber analyze --controls mise-en-place
# Remote: reads the mise files through the GitHub API
plumber analyze https://github.com/getplumber-examples/plumber-mise-example --controls mise-en-place
```

Both runs cover the whole repository; the blocks below keep only the findings under this directory. In the local block, the clone's absolute path is cut from the `at` line.

### Local

```
HIGH  ISSUE-1002  mise: lockfiles are turned off
      `lockfile/issue-1002/mise.toml` turns mise lockfiles off with `lockfile = false`
      ↳ at lockfile/issue-1002/mise.toml
```

### Remote (GitHub)

```
HIGH  ISSUE-1002  mise: lockfiles are turned off
      `lockfile/issue-1002/mise.toml` turns mise lockfiles off with `lockfile = false`
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1002/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1002).

## Fix

Set `lockfile = true` (or drop the line) and keep `mise.lock` committed.
