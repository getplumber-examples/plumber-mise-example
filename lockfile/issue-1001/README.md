# ISSUE-1001: no committed lockfile

`mise.toml` declares `node = "24"` and no `mise.lock` sits next to it.

## How it was made

No mise command was run here. `mise.toml` was written by hand and `mise lock` was never run, so the directory has no lockfile.

## Expected finding

```
HIGH  ISSUE-1001  `lockfile/issue-1001/mise.toml` declares tools but its lockfile `lockfile/issue-1001/mise.lock` is not committed
```

## Fix

```sh
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
git add mise.lock
```
