# ISSUE-1012: version that can't be read statically

`mise.toml` requests `age = "{{ env.AGE_VERSION | default(value='1.3.2') }}"`. mise renders the template when it runs, so `mise lock` locks age 1.3.2. Plumber reads files and never runs mise, so it can't tell which version is requested or check it against `forbiddenVersions`: it reports the request instead of passing it.

This directory gives two findings, not one. Plumber can't match a templated request to a lock entry either, so the lockfile check reports the tool as not locked (ISSUE-1003). Both come from the same template, and fixing it clears both.

## How it was made

```sh
cd versions/issue-1012
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

No hand edit: `mise.lock` is the untouched output. Its `specifiers` holds the rendered `1.3.2`, not the template.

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
HIGH  ISSUE-1003  mise: a tool is not locked
      Tool `age` in `versions/issue-1012/mise.toml` cannot be matched to `versions/issue-1012/mise.lock` because the version is a template, which Plumber cannot resolve without running mise
      ↳ at versions/issue-1012/mise.toml
HIGH  ISSUE-1012  mise: a tool version cannot be read statically
      Tool `age` = `{{ env.AGE_VERSION | default(value='1.3.2') }}` in `versions/issue-1012/mise.toml` cannot be read statically because the version is a template, which Plumber cannot resolve without running mise
      ↳ at versions/issue-1012/mise.toml
```

### Remote (GitHub)

```
HIGH  ISSUE-1003  mise: a tool is not locked
      Tool `age` in `versions/issue-1012/mise.toml` cannot be matched to `versions/issue-1012/mise.lock` because the version is a template, which Plumber cannot resolve without running mise
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/versions/issue-1012/mise.toml
HIGH  ISSUE-1012  mise: a tool version cannot be read statically
      Tool `age` = `{{ env.AGE_VERSION | default(value='1.3.2') }}` in `versions/issue-1012/mise.toml` cannot be read statically because the version is a template, which Plumber cannot resolve without running mise
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/versions/issue-1012/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#versionsissue-1012).

## Fix

Write the version as a quoted literal (`age = "1.3.2"`), run `mise lock`, and commit both files.
