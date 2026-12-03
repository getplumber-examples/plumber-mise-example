# ISSUE-1007: required platform not locked

`.plumber.yaml` sets `requiredPlatforms: [linux-x64, macos-arm64]`. `mise.lock` locks node for `linux-x64` only.

## How it was made

```sh
cd lockfile/issue-1007
mise trust mise.toml
rm mise.lock
mise lock --platform linux-x64
```

`mise.lock` is the untouched output. The defect comes from the command itself: `--platform` names only `linux-x64`, so `macos-arm64` is never locked.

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
LOW   ISSUE-1007  mise: a required platform is not locked
      `lockfile/issue-1007/mise.lock` does not lock `node` 24.23.0 for `macos-arm64`
      ↳ at lockfile/issue-1007/mise.lock
```

### Remote (GitHub)

```
LOW   ISSUE-1007  mise: a required platform is not locked
      `lockfile/issue-1007/mise.lock` does not lock `node` 24.23.0 for `macos-arm64`
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1007/mise.lock
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1007).

## Fix

```sh
mise lock --platform linux-x64,macos-arm64
```
