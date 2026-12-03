# ISSUE-1006: locked download without provenance

`mise.toml` requests `age = "1.3.2"`, which mise installs through the aqua backend (`aqua:FiloSottile/age`). `.plumber.yaml` sets `requireProvenance: ["aqua:*"]`, and the `linux-x64` entry has no `provenance`.

## How it was made

```sh
cd lockfile/issue-1006
mise trust mise.toml
rm mise.lock
mise lock --platform linux-x64,macos-arm64
```

mise records `provenance = "github-attestations"` on both platforms, since age publishes GitHub attestations. Then, by hand: the `provenance` line was deleted from `[tools.age."platforms.linux-x64"]`. The `macos-arm64` entry keeps it.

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
MED   ISSUE-1006  mise: a tool is locked without a provenance
      `lockfile/issue-1006/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` for `linux-x64` without provenance
      ↳ at lockfile/issue-1006/mise.lock
```

### Remote (GitHub)

```
MED   ISSUE-1006  mise: a tool is locked without a provenance
      `lockfile/issue-1006/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` for `linux-x64` without provenance
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1006/mise.lock
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#lockfileissue-1006).

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`. For a tool that publishes no provenance at all, list it in `exemptPackages` or narrow `requireProvenance`.
