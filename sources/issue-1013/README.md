# ISSUE-1013: tool not trusted

`mise.toml` installs gh from `github:cli/cli`. `.plumber.yaml` trusts `core:*`, `aqua:*` and `github:FiloSottile/*` only. The lock entry has checksums and provenance for both platforms, so the lockfile check passes: only the sources check fires.

## How it was made

```sh
cd sources/issue-1013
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
HIGH  ISSUE-1013  mise: a tool is not trusted
      Tool `github:cli/cli` in `sources/issue-1013/mise.toml` is `github:cli/cli`, which is not a trusted tool
      ↳ at sources/issue-1013/mise.toml
```

### Remote (GitHub)

```
HIGH  ISSUE-1013  mise: a tool is not trusted
      Tool `github:cli/cli` in `sources/issue-1013/mise.toml` is `github:cli/cli`, which is not a trusted tool
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/sources/issue-1013/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#sourcesissue-1013).

## Fix

Install gh from a trusted backend (`aqua:cli/cli`), or add `github:cli/*` to `trustedTools` once reviewed.
