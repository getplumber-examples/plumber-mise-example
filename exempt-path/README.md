# exemptPaths: no finding

`mise.toml` declares node and has no `mise.lock`, which is ISSUE-1001 anywhere else. `.plumber.yaml` lists `exempt-path/**` in `exemptPaths`, so Plumber reads nothing under this directory and reports nothing.

This is how a repository keeps example or fixture mise files that leave the lockfile out on purpose.

## How it was made

No mise command was run here. `mise.toml` was written by hand, and `mise lock` was never run.

## Expected finding

None. Remove `exempt-path/**` from `exemptPaths` and this directory gives:

```
HIGH  ISSUE-1001  `exempt-path/mise.toml` declares tools but its lockfile `exempt-path/mise.lock` is not committed
```
