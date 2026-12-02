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

## Expected finding

```
MED   ISSUE-1006  `lockfile/issue-1006/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` for `linux-x64` without provenance
```

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`. For a tool that publishes no provenance at all, list it in `exemptPackages` or narrow `requireProvenance`.
