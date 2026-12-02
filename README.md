# plumber-mise-example

Test fixture for Plumber's mise checks (control `mise-en-place`, issue codes `ISSUE-1001` to `ISSUE-1019`). Not a real project.

The root `mise.toml` and `mise.lock` are compliant and should produce no finding (see [Root lockfile](#root-lockfile)). Codes are numbered in sequence and each one has a subject: the check that raises it. The directories are grouped the same way, one folder per subject (`lockfile/`, `presence/`, `versions/`, `sources/`, `tasks/`) and one `issue-NNNN/` directory per code inside it. Each `issue-NNNN/` directory breaks one rule and should produce exactly that code, nothing else. A directory can hold one subdirectory per case (`tasks/issue-1017/`), each giving that code once. Its own `README.md` gives the mise commands that were run there and the hand edit, if any.

| Subject | Directory | Expected finding |
| :--- | :--- | :--- |
| lockfile | [`issue-1001/`](lockfile/issue-1001/) | `mise.toml` declares tools, no `mise.lock` committed |
| lockfile | [`issue-1002/`](lockfile/issue-1002/) | `[settings] lockfile = false` |
| lockfile | [`issue-1003/`](lockfile/issue-1003/) | `age` is requested but has no lock entry |
| lockfile | [`issue-1004/`](lockfile/issue-1004/) | `node` is locked for `macos-arm64` without a checksum |
| lockfile | [`issue-1005/`](lockfile/issue-1005/) | `age` is locked for `linux-x64` with provenance `minisign`, not in `trustedProvenance` |
| lockfile | [`issue-1006/`](lockfile/issue-1006/) | `age` (aqua backend) is locked for `linux-x64` without provenance |
| lockfile | [`issue-1007/`](lockfile/issue-1007/) | `node` is not locked for `macos-arm64`, a required platform |
| lockfile | [`issue-1008/`](lockfile/issue-1008/) | `lockfile_version = 4`, below the required 5 |
| lockfile | [`issue-1009/`](lockfile/issue-1009/) | `.tool-versions` declares `shellcheck`, which mise never locks |
| lockfile | [`issue-1018/`](lockfile/issue-1018/) | `age` (aqua backend) is locked with no platform table, so no URL or checksum |
| lockfile | [`issue-1019/`](lockfile/issue-1019/) | `mise.local.toml` is committed |
| presence | [`issue-1010/`](presence/issue-1010/) | none here: the repository has mise configs (the README shows how to see it) |
| versions | [`issue-1011/`](versions/issue-1011/) | `age = "latest"`, a forbidden version |
| versions | [`issue-1012/`](versions/issue-1012/) | `age` requests a template version; also gives ISSUE-1003 (see its README) |
| sources | [`issue-1013/`](sources/issue-1013/) | gh from `github:cli/cli`, not a trusted tool |
| sources | [`issue-1014/`](sources/issue-1014/) | `mise.lock` downloads age for `linux-x64` from `downloads.example.com` |
| sources | [`issue-1015/`](sources/issue-1015/) | `url_replacements` sends HashiCorp downloads to a mirror |
| sources | [`issue-1016/`](sources/issue-1016/) | age sets `platforms.linux-x64.url` |
| tasks | [`issue-1017/skipped-task/`](tasks/issue-1017/skipped-task/) | `task.skip` drops the inherited `lint` |
| tasks | [`issue-1017/disabled-dir/`](tasks/issue-1017/disabled-dir/) | `task.disable_paths` hides the root `mise-tasks/` holding `test` |
| | [`exempt-path/`](exempt-path/) | none: a config with no lockfile and one that is not valid TOML, skipped through `exemptPaths` |

`.plumber.yaml` sets `required: true` (the root passes it), turns on every lockfile option (`requireProvenance`, `trustedProvenance`, `requiredPlatforms`, `minimumLockfileVersion`) so that 1005 to 1008 and 1018 can fire, and lists `exempt-path/**` in `exemptPaths`. Every directory meets all of the options except the rule it is there to break. The `versions` check (ISSUE-1011) is not written there: it comes from `plumber:default`, which the file extends, so a Plumber build without that check still loads the config. The `sources` check (ISSUE-1013 to ISSUE-1016) is off in `plumber:default`, so `.plumber.yaml` turns it on: `trustedTools` is `core:*`, `aqua:*` and `github:FiloSottile/*`, `trustedRegistries` is `https://github.com/*` and `https://nodejs.org/*` (the hosts every other lockfile downloads from), and `trustedReplacement` and `trustedOptions` are empty. The `tasks` check (ISSUE-1017) is off in `plumber:default` too, so `.plumber.yaml` requires `[lint, test]`; the root declares both (`[tasks.lint]` and the executable `mise-tasks/test`), and every subdirectory inherits them.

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
plumber analyze --controls mise-en-place
```

Expected: twenty findings, one per `issue-*` directory or case subdirectory except `presence/issue-1010/` (none) and `versions/issue-1012/` (two), none at the root or in `exempt-path/`.

When a new mise check lands, add one directory per new code under the folder of its subject, with a `README.md` giving the commands run, and keep the root compliant.
