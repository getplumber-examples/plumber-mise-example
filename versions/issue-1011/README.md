# ISSUE-1011: forbidden version

`mise.toml` requests `node = "24"` and `age = "latest"`. `latest` is in `forbiddenVersions`. `mise.lock` still locks age to 1.3.2, with checksums and provenance, so the lockfile check passes: only the versions check fires. The next `mise lock --bump` or `mise upgrade` moves age with no change in `mise.toml`.

## How it was made

```sh
cd versions/issue-1011
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
```

No hand edit: `mise.lock` is the untouched output (`specifiers = ["latest"]`, `version = "1.3.2"`).

## Expected finding

```
HIGH  ISSUE-1011  Tool `age` in `versions/issue-1011/mise.toml` requests the forbidden version `latest`
```

## Fix

Write the exact version (`age = "1.3.2"`), run `mise lock --platform linux-x64,macos-arm64` again, and commit both files.
