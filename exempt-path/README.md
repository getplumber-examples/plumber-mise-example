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
(no finding)
```

### Remote (GitHub)

```
(no finding)
```

### Without the exemption

With `exemptPaths: []` in `.plumber.yaml`, the local run stops before any report:

```
Error: analysis failed: cannot read the mise files below; fix them or list their paths in mise.exemptPaths:
  - exempt-path/broken/mise.toml: toml: incomplete number
```

With `broken/` deleted as well, `mise.toml` gives:

```
HIGH  ISSUE-1001  mise: tools are declared and the lockfile is not committed
      `exempt-path/mise.toml` declares tools but its lockfile `exempt-path/mise.lock` is not committed
      ↳ at exempt-path/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../GITHUB-GITLAB-DIFF.md#exempt-path).
