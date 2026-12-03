# ISSUE-1019: mise local config committed

`mise.local.toml` is committed. mise loads a local config on every clone, CI included, so what it sets applies to everyone, while a reviewer reading `mise.toml` does not see it. mise documents local configs as personal files that [must not be committed](https://mise.jdx.dev/glossary.html#mise-local-toml).

The file only sets an `[env]` variable, so it changes nothing that `mise lock` or CI installs. The finding is about the file being committed, not about what it holds.

## How it was made

No mise command was run here. `mise.local.toml` was written by hand and added with `git add`. Plumber only reports a local config that git tracks: an untracked `mise.local.toml` on a developer's machine is not reported.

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
HIGH  ISSUE-1019  mise: a local config is committed
      `lockfile/issue-1019/mise.local.toml` is a mise local config committed to the repository, so every clone and CI run loads it
      ↳ at lockfile/issue-1019/mise.local.toml
```

### Remote (GitHub)

```
HIGH  ISSUE-1019  mise: a local config is committed
      `lockfile/issue-1019/mise.local.toml` is a mise local config committed to the repository, so every clone and CI run loads it
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1019/mise.local.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1019).

## Fix

Move what CI needs into `mise.toml`, delete the local config from the repository (`git rm --cached mise.local.toml`), and add `*.local.toml` to `.gitignore`.
