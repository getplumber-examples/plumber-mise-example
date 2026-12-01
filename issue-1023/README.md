# ISSUE-1023: download location overridden

`mise.toml` installs age from `github:FiloSottile/age`, which `.plumber.yaml` authorizes, but sets `platforms.linux-x64.url`, so on Linux mise downloads that URL instead of picking a release asset. Here the URL is the real upstream asset, so `mise lock` works and records a checksum; the check reports the override whatever the URL.

`mise lock` writes two `[[tools."github:FiloSottile/age"]]` entries with the same specifiers: one with the `url` option for linux-x64, one for macos-arm64. Plumber merges them, so both platforms count as locked.

## How it was made

```sh
cd issue-1023
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

No hand edit: `mise.lock` is the untouched output.

## Expected finding

```
MED   ISSUE-1023  Tool `github:FiloSottile/age` in `issue-1023/mise.toml` overrides its download location with `platforms.linux-x64.url` = `https://github.com/FiloSottile/age/releases/download/v{{ version }}/age-v{{ version }}-linux-amd64.tar.gz`
```

## Fix

Remove the `url` option so the backend picks the release asset itself, or list the tool in `exemptPackages` once you have reviewed the URL.
