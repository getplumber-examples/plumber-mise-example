# ISSUE-1010: no mise config while mise is required

`.plumber.yaml` sets `required: true`. ISSUE-1010 is raised once for a whole repository that commits no mise config outside `exemptPaths`. A `.tool-versions` file alone does not count.

This repository has mise configs, so it can't raise ISSUE-1010 itself. Running it here shows that the root passes the check. This directory has no `mise.toml` on purpose: a mise config here would only add another passing config.

## How to see it

Copy the `.plumber.yaml` into a repository with no mise config, then run Plumber from that repository's root:

```sh
mkdir /tmp/no-mise && cd /tmp/no-mise
git init -q
git remote add origin https://github.com/example/no-mise   # Plumber reads the provider from the remote
cp <this-repo>/.plumber.yaml .
printf 'node 24\n' > .tool-versions   # asdf's file: does not count as mise
PLUMBER_DISABLE_GITHUB_API=1 <plumber-checkout>/plumber analyze --controls mise-en-place
```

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
(no finding)
```

### Remote (GitHub)

```
(no finding)
```

### The recipe above, run with the same build

```
MED   ISSUE-1010  mise: the repository has no mise config
      The repository has no mise config (`mise.toml`), so the tools CI uses are not declared or locked with mise
      ↳ at mise.toml
```

The `at` path is the missing `mise.toml` at the root of the scratch repository (the run prints it absolute).

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#presenceissue-1010).

## Fix

Declare the tools CI uses in a `mise.toml`, run `mise lock`, and commit both files. Remove `required` if the repository does not use mise.
