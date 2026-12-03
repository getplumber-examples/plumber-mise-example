# ISSUE-1004: locked download without checksum

`mise.lock` locks node 24.23.0 for `macos-arm64` with a `url` and no `checksum`.

## How it was made

```sh
cd lockfile/issue-1004
mise trust mise.toml
rm mise.lock
mise lock --platform linux-x64,macos-arm64
```

Then, by hand: the `checksum` line was deleted from `[tools.node."platforms.macos-arm64"]`. The `linux-x64` entry keeps its checksum.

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
HIGH  ISSUE-1004  mise: a tool is locked without a checksum
      `lockfile/issue-1004/mise.lock` locks `node` 24.23.0 for `macos-arm64` without a checksum
      ↳ at lockfile/issue-1004/mise.lock
```

### Remote (GitHub)

```
HIGH  ISSUE-1004  mise: a tool is locked without a checksum
      `lockfile/issue-1004/mise.lock` locks `node` 24.23.0 for `macos-arm64` without a checksum
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1004/mise.lock
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1004).

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`.
