# exemptPaths: no finding, no error

`.plumber.yaml` lists `exempt-path/**` in `exemptPaths`, so Plumber reports nothing for the two configs here:

| File | Without the exemption |
| :--- | :--- |
| `mise.toml` | declares node and has no `mise.lock`: ISSUE-1001 |
| `broken/mise.toml` | is not valid TOML (the `age` line has no value): the run stops with an error naming the file |

This is how a repository keeps example or fixture mise files that leave the lockfile out, or are broken, on purpose.

## How it was made

No mise command was run here. Both files were written by hand, and `mise lock` was never run. mise refuses `broken/mise.toml`:

```sh
cd exempt-path/broken
mise trust mise.toml
mise lock --platform linux-x64,macos-arm64
#  × Invalid TOML in config file
#    ╰── string values must be quoted, expected literal string
```

## Expected finding

None. Remove `exempt-path/**` from `exemptPaths` and the run stops before any report:

```
Error: analysis failed: cannot read the mise files below; fix them or list their paths in mise.exemptPaths:
  - exempt-path/broken/mise.toml: toml: ...
```

With `broken/` fixed or removed, `mise.toml` then gives:

```
HIGH  ISSUE-1001  `exempt-path/mise.toml` declares tools but its lockfile `exempt-path/mise.lock` is not committed
```
