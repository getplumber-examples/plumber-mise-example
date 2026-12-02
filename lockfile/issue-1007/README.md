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

## Expected finding

```
LOW   ISSUE-1007  `lockfile/issue-1007/mise.lock` does not lock `node` 24.23.0 for `macos-arm64`
```

## Fix

```sh
mise lock --platform linux-x64,macos-arm64
```
