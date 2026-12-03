# ISSUE-1008: outdated lockfile format

`.plumber.yaml` sets `minimumLockfileVersion: 5`. `mise.lock` declares `lockfile_version = 4`.

## How it was made

```sh
cd lockfile/issue-1008
mise trust mise.toml
rm mise.lock
mise lock --platform linux-x64,macos-arm64
```

mise 2026.11.16 writes format 5. Then, by hand: `lockfile_version = 5` was changed to `lockfile_version = 4`, as if an older mise had written the file. The entries are otherwise valid in format 4.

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
LOW   ISSUE-1008  mise: the lockfile format is older than the minimum
      `lockfile/issue-1008/mise.lock` uses lockfile format 4, older than the required format 5
      ↳ at lockfile/issue-1008/mise.lock
```

### Remote (GitHub)

```
LOW   ISSUE-1008  mise: the lockfile format is older than the minimum
      `lockfile/issue-1008/mise.lock` uses lockfile format 4, older than the required format 5
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1008/mise.lock
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1008).

## Fix

Update mise, run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`.
