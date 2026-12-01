# ISSUE-1022: setting that redirects fetching

`mise.toml` sets `url_replacements` so every request to `https://releases.hashicorp.com/` goes to `https://hashicorp-mirror.example.com/`. `.plumber.yaml` authorizes no registry (`authorizedRegistries: []`). The tool, age, comes from aqua and never touches HashiCorp's host, so `mise lock` works and the lockfile check passes: only the sources check fires.

## How it was made

```sh
cd issue-1022
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

No hand edit: `mise.lock` is the untouched output.

## Expected finding

```
HIGH  ISSUE-1022  `issue-1022/mise.toml` sets `url_replacements` to `https://hashicorp-mirror.example.com/`, which is not an authorized registry
```

## Fix

Remove the replacement, or add the mirror to `authorizedRegistries` if you operate or trust it.
