# ISSUE-1018: locked without a download URL or checksum

`mise.toml` requests `age = "1.3.2"`, which mise installs through the aqua backend (`aqua:FiloSottile/age`), a backend that downloads a binary per platform. The lock entry in `mise.lock` has no platform table, so it records no URL and no checksum: `mise install --locked` downloads age with nothing to check it against.

## How it was made

```sh
cd lockfile/issue-1018
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

mise writes one `[tools.age."platforms.<platform>"]` table per platform, each with a `url` and a `checksum`. Then, by hand: both platform tables were deleted, leaving the `[[tools.age]]` entry with `version`, `backend` and `specifiers` only.

## Expected finding

```
HIGH  ISSUE-1018  `lockfile/issue-1018/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` with no platform, so no download URL or checksum
```

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`.
