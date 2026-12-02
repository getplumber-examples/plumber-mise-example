# ISSUE-1008: outdated lockfile format

`.plumber.yaml` sets `minimumLockfileVersion: 5`. `mise.lock` declares `lockfile_version = 4`.

## How it was made

```sh
cd lockfile/issue-1008
mise trust mise.toml
rm mise.lock
mise lock --platform linux-x64,macos-arm64
```

mise 2026.11.16 writes format 5. Then, by hand: `lockfile_version = 5` was changed to `lockfile_version = 4`, as if an older mise had written the file. The entries are otherwise valid in format 4.

## Expected finding

```
LOW   ISSUE-1008  `lockfile/issue-1008/mise.lock` uses lockfile format 4, older than the required format 5
```

## Fix

Update mise, run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`.
