# ISSUE-1009: mise file cannot be parsed

`mise.toml` is not valid TOML: the `age` line has no value. Plumber can't tell what the file pins, so it fails closed and reports it. The other directories keep their own findings.

## How it was made

`mise.toml` was written by hand. mise refuses it, so there is no lockfile:

```sh
cd issue-1009
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
#  × Invalid TOML in config file
#    ╰── string values must be quoted, expected literal string
```

## Expected finding

```
HIGH  ISSUE-1009  `issue-1009/mise.toml` cannot be read or parsed, so Plumber cannot check what it pins
```

## Fix

Fix the file so `mise lock` accepts it, then commit the lockfile. A fixture that is broken on purpose goes in `exemptPaths` instead.
