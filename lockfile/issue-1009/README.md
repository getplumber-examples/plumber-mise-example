# ISSUE-1009: tool declared in asdf's .tool-versions

`mise.toml` declares node. `.tool-versions` declares node and `shellcheck`. mise reads `.tool-versions` but never locks what it declares, so `shellcheck` stays unpinned.

## How it was made

```sh
cd lockfile/issue-1009
mise trust mise.toml
mise trust .tool-versions
rm mise.lock
mise lock --platform linux-x64,macos-arm64
```

`mise.lock` is the untouched output: it holds node and no `shellcheck` entry, which is the behavior this issue reports. node is not flagged because `mise.toml` declares it too.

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
MED   ISSUE-1009  mise: a tool is declared in asdf's .tool-versions
      `lockfile/issue-1009/.tool-versions` declares `shellcheck`, which mise reads but never locks
      ↳ at lockfile/issue-1009/.tool-versions
```

### Remote (GitHub)

```
MED   ISSUE-1009  mise: a tool is declared in asdf's .tool-versions
      `lockfile/issue-1009/.tool-versions` declares `shellcheck`, which mise reads but never locks
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1009/.tool-versions
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1009).

## Fix

Move `shellcheck` into `mise.toml`, run `mise lock` and drop it from `.tool-versions`.
