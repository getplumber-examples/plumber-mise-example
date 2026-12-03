# ISSUE-1011: forbidden version

`mise.toml` requests `node = "24"` and `age = "latest"`. `latest` is in `forbiddenVersions`. `mise.lock` still locks age to 1.3.2, with checksums and provenance, so the lockfile check passes: only the versions check fires. The next `mise lock --bump` or `mise upgrade` moves age with no change in `mise.toml`.

## How it was made

```sh
cd versions/issue-1011
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

No hand edit: `mise.lock` is the untouched output (`specifiers = ["latest"]`, `version = "1.3.2"`).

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
HIGH  ISSUE-1011  mise: a tool uses a forbidden version
      Tool `age` in `versions/issue-1011/mise.toml` requests the forbidden version `latest`
      ↳ at versions/issue-1011/mise.toml
```

### Remote (GitHub)

```
HIGH  ISSUE-1011  mise: a tool uses a forbidden version
      Tool `age` in `versions/issue-1011/mise.toml` requests the forbidden version `latest`
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/versions/issue-1011/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#versionsissue-1011).

## Fix

Write the exact version (`age = "1.3.2"`), run `mise lock --platform linux-x64,macos-arm64` again, and commit both files.
