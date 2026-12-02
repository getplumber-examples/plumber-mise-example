# ISSUE-1015: URL replacement not trusted

`mise.toml` sets `url_replacements` so every request to `https://releases.hashicorp.com/` goes to `https://hashicorp-mirror.example.com/`. `.plumber.yaml` trusts no replacement (`trustedReplacement: []`). The tool, age, comes from aqua and never touches HashiCorp's host, so `mise lock` works and the lockfile check passes: only the sources check fires.

## How it was made

```sh
cd sources/issue-1015
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

No hand edit: `mise.lock` is the untouched output.

## Expected finding

```
HIGH  ISSUE-1015  `sources/issue-1015/mise.toml` replaces download URLs with `https://hashicorp-mirror.example.com/`, which is not a trusted replacement
```

## Fix

Remove the replacement, or add the mirror to `trustedReplacement` if you operate or trust it.
