# ISSUE-1018: locked without a download URL or checksum

`mise.toml` requests `age = "1.3.2"`, which mise installs through the aqua backend (`aqua:FiloSottile/age`), a backend that downloads a binary per platform. The lock entry in `mise.lock` has no platform table, so it records no URL and no checksum: `mise install --locked` downloads age with nothing to check it against.

## How it was made

```sh
cd lockfile/issue-1018
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

mise writes one `[tools.age."platforms.<platform>"]` table per platform, each with a `url` and a `checksum`. Then, by hand: both platform tables were deleted, leaving the `[[tools.age]]` entry with `version`, `backend` and `specifiers` only.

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
HIGH  ISSUE-1018  mise: a tool is locked without a download URL or checksum
      `lockfile/issue-1018/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` with no platform, so no download URL or checksum
      ↳ at lockfile/issue-1018/mise.lock
```

### Remote (GitHub)

```
HIGH  ISSUE-1018  mise: a tool is locked without a download URL or checksum
      `lockfile/issue-1018/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` with no platform, so no download URL or checksum
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1018/mise.lock
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1018).

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`.
