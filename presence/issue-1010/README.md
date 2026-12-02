# ISSUE-1010: no mise config while mise is required

`.plumber.yaml` sets `required: true`. ISSUE-1010 is raised once for a whole repository that commits no mise config outside `exemptPaths`. A `.tool-versions` file alone does not count.

This repository has mise configs, so it can't raise ISSUE-1010 itself. Running it here shows that the root passes the check. This directory has no `mise.toml` on purpose: a mise config here would only add another passing config.

## How to see it

Copy the `.plumber.yaml` into a repository with no mise config, then run Plumber from that repository's root:

```sh
mkdir /tmp/no-mise && cd /tmp/no-mise
git init -q
cp <this-repo>/.plumber.yaml .
printf 'node 24\n' > .tool-versions   # asdf's file: does not count as mise
PLUMBER_DISABLE_GITHUB_API=1 <plumber-checkout>/plumber analyze --controls mise-en-place
```

## Expected finding

```
MED   ISSUE-1010  The repository has no mise config (`mise.toml`), so the tools CI uses are not declared or locked with mise
```

## Fix

Declare the tools CI uses in a `mise.toml`, run `mise lock`, and commit both files. Remove `required` if the repository does not use mise.
