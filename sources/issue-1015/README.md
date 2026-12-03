# ISSUE-1015: URL replacement not trusted

`mise.toml` sets `url_replacements` so every request to `https://releases.hashicorp.com/` goes to `https://hashicorp-mirror.example.com/`. `.plumber.yaml` trusts no replacement (`trustedReplacement: []`). The tool, age, comes from aqua and never touches HashiCorp's host, so `mise lock` works and the lockfile check passes: only the sources check fires.

## How it was made

```sh
cd sources/issue-1015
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
HIGH  ISSUE-1015  mise: a URL replacement is not trusted
      `sources/issue-1015/mise.toml` replaces download URLs with `https://hashicorp-mirror.example.com/`, which is not a trusted replacement
      ↳ at sources/issue-1015/mise.toml
```

### Remote (GitHub)

```
HIGH  ISSUE-1015  mise: a URL replacement is not trusted
      `sources/issue-1015/mise.toml` replaces download URLs with `https://hashicorp-mirror.example.com/`, which is not a trusted replacement
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/sources/issue-1015/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#sourcesissue-1015).

## Fix

Remove the replacement, or add the mirror to `trustedReplacement` if you operate or trust it.
