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

## Expected findings

```
HIGH  ISSUE-1012  Tool `age` = `{{ env.AGE_VERSION | default(value='1.3.2') }}` in `versions/issue-1012/mise.toml` cannot be read statically because the version is a template, which Plumber cannot resolve without running mise
HIGH  ISSUE-1003  Tool `age` in `versions/issue-1012/mise.toml` cannot be matched to `versions/issue-1012/mise.lock` because the version is a template, which Plumber cannot resolve without running mise
```

## Fix

Write the version as a quoted literal (`age = "1.3.2"`), run `mise lock`, and commit both files.
