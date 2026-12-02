# ISSUE-1019: mise local config committed

`mise.local.toml` is committed. mise loads a local config on every clone, CI included, so what it sets applies to everyone, while a reviewer reading `mise.toml` does not see it. mise documents local configs as personal files that [must not be committed](https://mise.jdx.dev/glossary.html#mise-local-toml).

The file only sets an `[env]` variable, so it changes nothing that `mise lock` or CI installs. The finding is about the file being committed, not about what it holds.

## How it was made

No mise command was run here. `mise.local.toml` was written by hand and added with `git add`. Plumber only reports a local config that git tracks: an untracked `mise.local.toml` on a developer's machine is not reported.

## Expected finding

```
HIGH  ISSUE-1019  `lockfile/issue-1019/mise.local.toml` is a mise local config committed to the repository, so every clone and CI run loads it
```

## Fix

Move what CI needs into `mise.toml`, delete the local config from the repository (`git rm --cached mise.local.toml`), and add `*.local.toml` to `.gitignore`.
