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

## Expected finding

```
HIGH  ISSUE-1002  `lockfile/issue-1002/mise.toml` turns mise lockfiles off with `lockfile = false`
```

## Fix

Set `lockfile = true` (or drop the line) and keep `mise.lock` committed.
