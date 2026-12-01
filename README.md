# plumber-mise-example

Test fixture for Plumber's mise checks (control `packageManagersMustBeCompliant`, issue codes `ISSUE-1001` to `ISSUE-1031`). Not a real project.

The root `mise.toml` and `mise.lock` are compliant and should produce no finding (see [Root lockfile](#root-lockfile)). Each `issue-NNNN/` directory breaks one rule and should produce exactly that code, nothing else. A directory can hold one subdirectory per case (`issue-1031/`), each giving that code once. Its own `README.md` gives the mise commands that were run there and the hand edit, if any.

| Directory | Expected finding |
| :--- | :--- |
| [`issue-1001/`](issue-1001/) | `mise.toml` declares tools, no `mise.lock` committed |
| [`issue-1002/`](issue-1002/) | `[settings] lockfile = false` |
| [`issue-1003/`](issue-1003/) | `age` is requested but has no lock entry |
| [`issue-1004/`](issue-1004/) | `node` is locked for `macos-arm64` without a checksum |
| [`issue-1005/`](issue-1005/) | `age` (aqua backend) is locked for `linux-x64` without provenance |
| [`issue-1006/`](issue-1006/) | `node` is not locked for `macos-arm64`, a required platform |
| [`issue-1007/`](issue-1007/) | `lockfile_version = 4`, below the required 5 |
| [`issue-1008/`](issue-1008/) | `.tool-versions` declares `shellcheck`, which mise never locks |
| [`issue-1009/`](issue-1009/) | `mise.toml` is not valid TOML |
| [`issue-1011/`](issue-1011/) | `age = "latest"`, a forbidden version |
| [`issue-1021/`](issue-1021/) | gh from `github:cli/cli`, not an authorized source |
| [`issue-1022/`](issue-1022/) | `url_replacements` sends HashiCorp downloads to a mirror |
| [`issue-1023/`](issue-1023/) | age on an authorized backend sets `platforms.linux-x64.url` |
| [`issue-1031/skipped-task/`](issue-1031/skipped-task/) | `task.skip` drops the inherited `lint` |
| [`issue-1031/disabled-dir/`](issue-1031/disabled-dir/) | `task.disable_paths` hides the root `mise-tasks/` holding `test` |
| [`exempt-path/`](exempt-path/) | none: a config with no lockfile, skipped through `exemptPaths` |

`.plumber.yaml` turns on every lockfile option (`requireProvenance`, `requiredPlatforms`, `minimumLockfileVersion`) so that 1005 to 1007 can fire, and lists `exempt-path/**` in `exemptPaths`. Every directory meets all of the options except the rule it is there to break. The `versions` check (ISSUE-1011) is not written there: it comes from `plumber:default`, which the file extends, so a Plumber build without that check still loads the config. The `sources` check (ISSUE-1021 to ISSUE-1023) is off in `plumber:default`, so `.plumber.yaml` turns it on: `authorizedSources` is `core:*`, `aqua:*` and `github:FiloSottile/*`, and `authorizedRegistries` is empty. The `tasks` check (ISSUE-1031) is off in `plumber:default` too, so `.plumber.yaml` requires `lint AND test`; the root declares both (`[tasks.lint]` and the executable `mise-tasks/test`), and every subdirectory inherits them.

## Root lockfile

Made with mise 2026.11.16:

```sh
mise trust mise.toml
rm mise.lock
mise lock --platform linux-x64,macos-arm64
```

`mise.lock` is the untouched output: format 5, node 24.23.0 (from `node = "24"`) and age 1.3.2 through `aqua:FiloSottile/age`, each with a checksum for both platforms, and `provenance = "github-attestations"` on age. That meets every option in `.plumber.yaml`.

CI (`.github/workflows/ci.yml`) installs these tools on every push with `mise install --locked`, which fails if a download doesn't match the lockfile.

## Run it

Plumber reads mise files from the local checkout only, so run it from a clone:

```sh
git clone https://github.com/getplumber-examples/plumber-mise-example
cd plumber-mise-example
plumber analyze --controls packageManagersMustBeCompliant
```

Expected: fifteen findings, one per `issue-*` directory or case subdirectory, none at the root or in `exempt-path/`.

When a new mise check lands, add one directory per new code, with a `README.md` giving the commands run, and keep the root compliant.
