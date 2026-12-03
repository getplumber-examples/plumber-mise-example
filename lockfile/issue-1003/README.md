# ISSUE-1003: tool with no lock entry

`mise.toml` requests `node = "24"` and `age = "1.3.2"`. `mise.lock` only locks node.

## How it was made

```sh
cd lockfile/issue-1003
mise trust mise.toml
rm mise.lock
mise lock --platform linux-x64,macos-arm64
```

Then, by hand: the whole `[[tools.age]]` entry and its two `platforms` tables were deleted from `mise.lock`. This is the state a lockfile is in when someone adds a tool to `mise.toml` and forgets to run `mise lock`.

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
      Tool `age` = `1.3.2` in `lockfile/issue-1003/mise.toml` has no entry in `lockfile/issue-1003/mise.lock`
      ↳ at lockfile/issue-1003/mise.toml
```

### Remote (GitHub)

```
HIGH  ISSUE-1003  mise: a tool is not locked
      Tool `age` = `1.3.2` in `lockfile/issue-1003/mise.toml` has no entry in `lockfile/issue-1003/mise.lock`
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1003/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1003).

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`.
