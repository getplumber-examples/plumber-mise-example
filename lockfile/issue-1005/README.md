# ISSUE-1005: locked download with an untrusted provenance

`mise.toml` requests `age = "1.3.2"`, which mise installs through the aqua backend (`aqua:FiloSottile/age`). `.plumber.yaml` sets `trustedProvenance: [slsa, github-attestations, cosign]`, and the `linux-x64` entry records `provenance = "minisign"`, a kind outside that list.

## How it was made

```sh
cd lockfile/issue-1005
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

mise records `provenance = "github-attestations"` on both platforms, since age publishes GitHub attestations. Then, by hand: in `[tools.age."platforms.linux-x64"]`, `provenance = "github-attestations"` was changed to `provenance = "minisign"`. The `macos-arm64` entry keeps `github-attestations`.

## Expected finding

```
MED   ISSUE-1005  `lockfile/issue-1005/mise.lock` locks `age` 1.3.2 for `linux-x64` with provenance `minisign`, which is not trusted
```

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again so mise records the provenance the source publishes, and commit `mise.lock`. Add the kind to `trustedProvenance` only once you have reviewed how it is verified.
