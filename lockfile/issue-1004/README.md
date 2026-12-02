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

## Expected finding

```
HIGH  ISSUE-1004  `lockfile/issue-1004/mise.lock` locks `node` 24.23.0 for `macos-arm64` without a checksum
```

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`.
