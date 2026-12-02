# ISSUE-1013: tool not trusted

`mise.toml` installs gh from `github:cli/cli`. `.plumber.yaml` trusts `core:*`, `aqua:*` and `github:FiloSottile/*` only. The lock entry has checksums and provenance for both platforms, so the lockfile check passes: only the sources check fires.

## How it was made

```sh
cd sources/issue-1013
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

No hand edit: `mise.lock` is the untouched output.

## Expected finding

```
HIGH  ISSUE-1013  Tool `github:cli/cli` in `sources/issue-1013/mise.toml` is `github:cli/cli`, which is not a trusted tool
```

## Fix

Install gh from a trusted backend (`aqua:cli/cli`), or add `github:cli/*` to `trustedTools` once reviewed.
