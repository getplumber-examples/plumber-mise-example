# ISSUE-1014: locked download URL not a trusted registry

`mise.toml` requests `age = "1.3.2"` through the aqua backend, a trusted tool. The `linux-x64` entry of `mise.lock` records a download `url` on `downloads.example.com`, which `trustedRegistries` (`https://github.com/*`, `https://nodejs.org/*`) does not list. That URL is the one `mise install --locked` downloads, so a change to `mise.lock` alone points the tool at another host.

The checksum and provenance stay those of the real asset, so the lockfile check passes: only the sources check fires.

## How it was made

```sh
cd sources/issue-1014
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

Then, by hand: in `[tools.age."platforms.linux-x64"]`, `url` was changed from `https://github.com/FiloSottile/age/releases/download/v1.3.2/age-v1.3.2-linux-amd64.tar.gz` to `https://downloads.example.com/age/age-v1.3.2-linux-amd64.tar.gz`. The `macos-arm64` entry is untouched.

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
HIGH  ISSUE-1014  mise: a locked download URL is not a trusted registry
      `sources/issue-1014/mise.lock` locks `age` for `linux-x64` from `https://downloads.example.com/age/age-v1.3.2-linux-amd64.tar.gz`, which is not a trusted registry
      ↳ at sources/issue-1014/mise.lock
```

### Remote (GitHub)

```
HIGH  ISSUE-1014  mise: a locked download URL is not a trusted registry
      `sources/issue-1014/mise.lock` locks `age` for `linux-x64` from `https://downloads.example.com/age/age-v1.3.2-linux-amd64.tar.gz`, which is not a trusted registry
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/sources/issue-1014/mise.lock
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#sourcesissue-1014).

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again so the lockfile records the upstream URL, and commit `mise.lock`. Add the host to `trustedRegistries` only if you operate or trust it.
