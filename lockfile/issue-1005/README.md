# ISSUE-1005: locked download with an untrusted provenance

`mise.toml` requests `age = "1.3.2"`, which mise installs through the aqua backend (`aqua:FiloSottile/age`). `.plumber.yaml` sets `trustedProvenance: [slsa, github-attestations, cosign]`, and the `linux-x64` entry records `provenance = "minisign"`, a kind outside that list.

## How it was made

```sh
cd lockfile/issue-1005
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

mise records `provenance = "github-attestations"` on both platforms, since age publishes GitHub attestations. Then, by hand: in `[tools.age."platforms.linux-x64"]`, `provenance = "github-attestations"` was changed to `provenance = "minisign"`. The `macos-arm64` entry keeps `github-attestations`.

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
MED   ISSUE-1005  mise: a tool is locked with an untrusted provenance
      `lockfile/issue-1005/mise.lock` locks `age` 1.3.2 for `linux-x64` with provenance `minisign`, which is not trusted
      ↳ at lockfile/issue-1005/mise.lock
```

### Remote (GitHub)

```
MED   ISSUE-1005  mise: a tool is locked with an untrusted provenance
      `lockfile/issue-1005/mise.lock` locks `age` 1.3.2 for `linux-x64` with provenance `minisign`, which is not trusted
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1005/mise.lock
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1005).

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again so mise records the provenance the source publishes, and commit `mise.lock`. Add the kind to `trustedProvenance` only once you have reviewed how it is verified.
