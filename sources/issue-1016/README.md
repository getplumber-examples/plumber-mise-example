# ISSUE-1016: tool option sets an untrusted URL

`mise.toml` installs age from `github:FiloSottile/age`, which `.plumber.yaml` trusts, but sets `platforms.linux-x64.url`, so on Linux mise downloads that URL instead of picking a release asset. Here the URL is the real upstream asset, so `mise lock` works and records a checksum; `trustedOptions` is empty, so the check reports the option whatever the URL.

`mise lock` writes two `[[tools."github:FiloSottile/age"]]` entries with the same specifiers: one with the `url` option for linux-x64, one for macos-arm64. Plumber merges them, so both platforms count as locked.

## How it was made

```sh
cd sources/issue-1016
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

No hand edit: `mise.lock` is the untouched output.

## Plumber output

Run from the root of a clone of this repository, with Plumber built from getplumber/plumber#681 (`feature/254-mise-remote`, commit 8d1dcbe):

```sh
# Local: reads the mise files of the clone
plumber analyze --controls mise-en-place
# Remote: reads the mise files through the GitHub API
plumber analyze https://github.com/getplumber-examples/plumber-mise-example --controls mise-en-place
```

Both runs cover the whole repository; the blocks below keep only the findings under this directory. In the local block, the clone's absolute path is cut from the `at` line.

### Local

```
MED   ISSUE-1016  mise: a tool option sets an untrusted URL
      Tool `github:FiloSottile/age` in `sources/issue-1016/mise.toml` sets `platforms.linux-x64.url` to `https://github.com/FiloSottile/age/releases/download/v{{ version }}/age-v{{ version }}-linux-amd64.tar.gz`, which is not a trusted option
      ↳ at sources/issue-1016/mise.toml
```

### Remote (GitHub)

```
MED   ISSUE-1016  mise: a tool option sets an untrusted URL
      Tool `github:FiloSottile/age` in `sources/issue-1016/mise.toml` sets `platforms.linux-x64.url` to `https://github.com/FiloSottile/age/releases/download/v{{ version }}/age-v{{ version }}-linux-amd64.tar.gz`, which is not a trusted option
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/sources/issue-1016/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#sourcesissue-1016).

## Fix

Remove the `url` option so the backend picks the release asset itself, or add the URL to `trustedOptions` once you have reviewed it.
