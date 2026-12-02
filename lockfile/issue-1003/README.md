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

## Expected finding

```
HIGH  ISSUE-1003  Tool `age` = `1.3.2` in `lockfile/issue-1003/mise.toml` has no entry in `lockfile/issue-1003/mise.lock`
```

## Fix

Run `mise lock --platform linux-x64,macos-arm64` again and commit `mise.lock`.
