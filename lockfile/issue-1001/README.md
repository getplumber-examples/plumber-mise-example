# ISSUE-1001: no committed lockfile

`mise.toml` declares `node = "24"` and no `mise.lock` sits next to it.

## How it was made

No mise command was run here. `mise.toml` was written by hand and `mise lock` was never run, so the directory has no lockfile.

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
HIGH  ISSUE-1001  mise: tools are declared and the lockfile is not committed
      `lockfile/issue-1001/mise.toml` declares tools but its lockfile `lockfile/issue-1001/mise.lock` is not committed
      ↳ at lockfile/issue-1001/mise.toml
```

### Remote (GitHub)

```
HIGH  ISSUE-1001  mise: tools are declared and the lockfile is not committed
      `lockfile/issue-1001/mise.toml` declares tools but its lockfile `lockfile/issue-1001/mise.lock` is not committed
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1001/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1001).

## Fix

```sh
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
git add mise.lock
```
