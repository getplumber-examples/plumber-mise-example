# plumber-mise-example

Test fixture for Plumber's mise checks (control `packageManagersMustBeCompliant`, issue codes `ISSUE-1001` to `ISSUE-1008`). Not a real project.

The root `mise.toml` and `mise.lock` are compliant and should produce no finding. The lock data is real: node 24.21.0 from nodejs.org and age 1.3.2 from GitHub with GitHub attestations, and CI installs it with `mise install --locked`.

Each `issue-NNNN/` directory breaks one rule and should produce exactly that code, nothing else:

| Directory | Expected finding |
| :--- | :--- |
| `issue-1001/` | `mise.toml` declares tools, no `mise.lock` committed |
| `issue-1002/` | `[settings] lockfile = false` |
| `issue-1003/` | `age` is requested but has no lock entry |
| `issue-1004/` | `node` is locked for `macos-arm64` without a checksum |
| `issue-1005/` | `age` (aqua backend) is locked for `linux-x64` without provenance |
| `issue-1006/` | `node` is not locked for `macos-arm64`, a required platform |
| `issue-1007/` | `lockfile_version = 4`, below the required 5 |
| `issue-1008/` | `.tool-versions` declares `shellcheck`, which mise never locks |

`.plumber.yaml` turns on every lockfile option (`requireProvenance`, `requiredPlatforms`, `minimumLockfileVersion`) so that 1005 to 1007 can fire. Every directory meets all of them except the rule it is there to break.

## Run it

Plumber reads mise files from the local checkout only, so run it from a clone:

```sh
git clone https://github.com/getplumber-examples/plumber-mise-example
cd plumber-mise-example
plumber analyze --controls packageManagersMustBeCompliant
```

Expected: eight findings, one per `issue-*` directory, none at the root.

When a new mise check lands, add one directory per new code and keep the root compliant.
