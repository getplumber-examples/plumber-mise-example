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

## Expected finding

```
MED   ISSUE-1009  `lockfile/issue-1009/.tool-versions` declares `shellcheck`, which mise reads but never locks
```

## Fix

Move `shellcheck` into `mise.toml`, run `mise lock` and drop it from `.tool-versions`.
