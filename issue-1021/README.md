# ISSUE-1021: unauthorized source

`mise.toml` installs gh from `github:cli/cli`. `.plumber.yaml` authorizes `core:*`, `aqua:*` and `github:FiloSottile/*` only. The lock entry has checksums and provenance for both platforms, so the lockfile check passes: only the sources check fires.

## How it was made

```sh
cd issue-1021
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

No hand edit: `mise.lock` is the untouched output.

## Expected finding

```
HIGH  ISSUE-1021  Tool `github:cli/cli` in `issue-1021/mise.toml` comes from `github:cli/cli`, which is not an authorized source
```

## Fix

Install gh from an authorized backend (`aqua:cli/cli`), or add `github:cli/*` to `authorizedSources` once reviewed.
