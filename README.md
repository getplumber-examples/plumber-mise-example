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

Plumber reads the mise files from a local clone, or through the GitHub API when you pass the repository URL. Both runs below use Plumber built from getplumber/plumber#681 (`feature/254-mise-remote`, commit 8d1dcbe), and both start from the root of a clone, because `.plumber.yaml` is read from there:

```sh
git clone https://github.com/getplumber-examples/plumber-mise-example
cd plumber-mise-example

# Local: reads the mise files of the clone
plumber analyze --controls mise-en-place

# Remote: reads the mise files through the GitHub API
plumber analyze https://github.com/getplumber-examples/plumber-mise-example --controls mise-en-place
```

Expected: twenty findings, one per `issue-*` directory or case subdirectory except `presence/issue-1010/` (none) and `versions/issue-1012/` (two), none at the root or in `exempt-path/`. Each directory's `README.md` shows its lines from these runs, and [`GITHUB-GITLAB-DIFF.md`](GITHUB-GITLAB-DIFF.md) compares them with the runs on the other host.

The blocks below hold the findings part of each output, without the banner and the list of skipped controls. In the local output, the clone's absolute path is cut from the `at` lines.

### Local output

```
────────────────────
✗ Individual findings (20)
────────────────────

 LOW   ISSUE-1007  mise: a required platform is not locked
       │
       └──▶ `lockfile/issue-1007/mise.lock` does not lock `node` 24.23.0 for `macos-arm64`
            ↳ at lockfile/issue-1007/mise.lock

       Fix    lock the tool for every required platform
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1007

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 LOW   ISSUE-1008  mise: the lockfile format is older than the minimum
       │
       └──▶ `lockfile/issue-1008/mise.lock` uses lockfile format 4, older than the required format 5
            ↳ at lockfile/issue-1008/mise.lock

       Fix    upgrade the mise lockfile format
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1008

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1005  mise: a tool is locked with an untrusted provenance
       │
       └──▶ `lockfile/issue-1005/mise.lock` locks `age` 1.3.2 for `linux-x64` with provenance
            `minisign`, which is not trusted
            ↳ at lockfile/issue-1005/mise.lock

       Fix    lock the tool with a trusted provenance
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1005

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1006  mise: a tool is locked without a provenance
       │
       └──▶ `lockfile/issue-1006/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` for
            `linux-x64` without provenance
            ↳ at lockfile/issue-1006/mise.lock

       Fix    lock the tool with its provenance
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1006

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1009  mise: a tool is declared in asdf's .tool-versions
       │
       └──▶ `lockfile/issue-1009/.tool-versions` declares `shellcheck`, which mise reads but never
            locks
            ↳ at lockfile/issue-1009/.tool-versions

       Fix    move the tool from .tool-versions to mise.toml
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1009

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1016  mise: a tool option sets an untrusted URL
       │
       └──▶ Tool `github:FiloSottile/age` in `sources/issue-1016/mise.toml` sets
            `platforms.linux-x64.url` to `https://github.com/FiloSottile/age/releases/download/v{{
            version }}/age-v{{ version }}-linux-amd64.tar.gz`, which is not a trusted option
            ↳ at sources/issue-1016/mise.toml

       Fix    let the backend fetch from its own source
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1016

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1017  mise: a project misses required tasks (2 findings)
       │
       ├──▶ `tasks/issue-1017/disabled-dir/mise.toml` does not declare the required tasks: missing
       │    `test`
       │    ↳ at tasks/issue-1017/disabled-dir/mise.toml
       └──▶ `tasks/issue-1017/skipped-task/mise.toml` does not declare the required tasks: missing
            `lint`
            ↳ at tasks/issue-1017/skipped-task/mise.toml

       Fix    declare the required tasks
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1017

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1001  mise: tools are declared and the lockfile is not committed
       │
       └──▶ `lockfile/issue-1001/mise.toml` declares tools but its lockfile
            `lockfile/issue-1001/mise.lock` is not committed
            ↳ at lockfile/issue-1001/mise.toml

       Fix    commit the mise lockfile
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1001

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1002  mise: lockfiles are turned off
       │
       └──▶ `lockfile/issue-1002/mise.toml` turns mise lockfiles off with `lockfile = false`
            ↳ at lockfile/issue-1002/mise.toml

       Fix    turn mise lockfiles back on
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1002

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1003  mise: a tool is not locked (2 findings)
       │
       ├──▶ Tool `age` = `1.3.2` in `lockfile/issue-1003/mise.toml` has no entry in
       │    `lockfile/issue-1003/mise.lock`
       │    ↳ at lockfile/issue-1003/mise.toml
       └──▶ Tool `age` in `versions/issue-1012/mise.toml` cannot be matched to
            `versions/issue-1012/mise.lock` because the version is a template, which Plumber cannot
            resolve without running mise
            ↳ at versions/issue-1012/mise.toml

       Fix    run mise lock and commit the lockfile
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1003

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1004  mise: a tool is locked without a checksum
       │
       └──▶ `lockfile/issue-1004/mise.lock` locks `node` 24.23.0 for `macos-arm64` without a
            checksum
            ↳ at lockfile/issue-1004/mise.lock

       Fix    lock the tool with a checksum
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1004

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1011  mise: a tool uses a forbidden version
       │
       └──▶ Tool `age` in `versions/issue-1011/mise.toml` requests the forbidden version `latest`
            ↳ at versions/issue-1011/mise.toml

       Fix    pin the tool to an exact version
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1011

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1012  mise: a tool version cannot be read statically
       │
       └──▶ Tool `age` = `{{ env.AGE_VERSION | default(value='1.3.2') }}` in
            `versions/issue-1012/mise.toml` cannot be read statically because the version is a
            template, which Plumber cannot resolve without running mise
            ↳ at versions/issue-1012/mise.toml

       Fix    write the version as a quoted literal
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1012

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1013  mise: a tool is not trusted
       │
       └──▶ Tool `github:cli/cli` in `sources/issue-1013/mise.toml` is `github:cli/cli`, which is
            not a trusted tool
            ↳ at sources/issue-1013/mise.toml

       Fix    install the tool from a trusted backend
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1013

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1014  mise: a locked download URL is not a trusted registry
       │
       └──▶ `sources/issue-1014/mise.lock` locks `age` for `linux-x64` from
            `https://downloads.example.com/age/age-v1.3.2-linux-amd64.tar.gz`, which is not a
            trusted registry
            ↳ at sources/issue-1014/mise.lock

       Fix    lock the tool from a trusted registry
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1014

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1015  mise: a URL replacement is not trusted
       │
       └──▶ `sources/issue-1015/mise.toml` replaces download URLs with
            `https://hashicorp-mirror.example.com/`, which is not a trusted replacement
            ↳ at sources/issue-1015/mise.toml

       Fix    remove the URL replacement, or trust its target
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1015

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1018  mise: a tool is locked without a download URL or checksum
       │
       └──▶ `lockfile/issue-1018/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` with no
            platform, so no download URL or checksum
            ↳ at lockfile/issue-1018/mise.lock

       Fix    lock the tool with its download URL and checksum
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1018

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1019  mise: a local config is committed
       │
       └──▶ `lockfile/issue-1019/mise.local.toml` is a mise local config committed to the
            repository, so every clone and CI run loads it
            ↳ at lockfile/issue-1019/mise.local.toml

       Fix    move the local config into mise.toml and stop committing it
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1019

────────────────────
Score
────────────────────

  ██████╗  Plumber Score  70 / 100  ███████████████████░░░░░░░░░
 ██╔════╝  Status: FAILED (gate blocks at 100 pts)
 ██║
 ██║       Best fix: run mise lock and commit the lockfile.
 ╚██████╗
  ╚═════╝
```

### Remote output (GitHub)

```
────────────────────
✗ Individual findings (20)
────────────────────

 LOW   ISSUE-1007  mise: a required platform is not locked
       │
       └──▶ `lockfile/issue-1007/mise.lock` does not lock `node` 24.23.0 for `macos-arm64`
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1007/mise.lock

       Fix    lock the tool for every required platform
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1007

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 LOW   ISSUE-1008  mise: the lockfile format is older than the minimum
       │
       └──▶ `lockfile/issue-1008/mise.lock` uses lockfile format 4, older than the required format 5
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1008/mise.lock

       Fix    upgrade the mise lockfile format
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1008

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1005  mise: a tool is locked with an untrusted provenance
       │
       └──▶ `lockfile/issue-1005/mise.lock` locks `age` 1.3.2 for `linux-x64` with provenance
            `minisign`, which is not trusted
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1005/mise.lock

       Fix    lock the tool with a trusted provenance
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1005

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1006  mise: a tool is locked without a provenance
       │
       └──▶ `lockfile/issue-1006/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` for
            `linux-x64` without provenance
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1006/mise.lock

       Fix    lock the tool with its provenance
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1006

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1009  mise: a tool is declared in asdf's .tool-versions
       │
       └──▶ `lockfile/issue-1009/.tool-versions` declares `shellcheck`, which mise reads but never
            locks
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1009/.tool-versions

       Fix    move the tool from .tool-versions to mise.toml
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1009

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1016  mise: a tool option sets an untrusted URL
       │
       └──▶ Tool `github:FiloSottile/age` in `sources/issue-1016/mise.toml` sets
            `platforms.linux-x64.url` to `https://github.com/FiloSottile/age/releases/download/v{{
            version }}/age-v{{ version }}-linux-amd64.tar.gz`, which is not a trusted option
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/sources/issue-1016/mise.toml

       Fix    let the backend fetch from its own source
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1016

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 MED   ISSUE-1017  mise: a project misses required tasks (2 findings)
       │
       ├──▶ `tasks/issue-1017/disabled-dir/mise.toml` does not declare the required tasks: missing
       │    `test`
       │    ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/tasks/issue-1017/disabled-dir/mise.toml
       └──▶ `tasks/issue-1017/skipped-task/mise.toml` does not declare the required tasks: missing
            `lint`
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/tasks/issue-1017/skipped-task/mise.toml

       Fix    declare the required tasks
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1017

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1001  mise: tools are declared and the lockfile is not committed
       │
       └──▶ `lockfile/issue-1001/mise.toml` declares tools but its lockfile
            `lockfile/issue-1001/mise.lock` is not committed
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1001/mise.toml

       Fix    commit the mise lockfile
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1001

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1002  mise: lockfiles are turned off
       │
       └──▶ `lockfile/issue-1002/mise.toml` turns mise lockfiles off with `lockfile = false`
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1002/mise.toml

       Fix    turn mise lockfiles back on
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1002

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1003  mise: a tool is not locked (2 findings)
       │
       ├──▶ Tool `age` = `1.3.2` in `lockfile/issue-1003/mise.toml` has no entry in
       │    `lockfile/issue-1003/mise.lock`
       │    ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1003/mise.toml
       └──▶ Tool `age` in `versions/issue-1012/mise.toml` cannot be matched to
            `versions/issue-1012/mise.lock` because the version is a template, which Plumber cannot
            resolve without running mise
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/versions/issue-1012/mise.toml

       Fix    run mise lock and commit the lockfile
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1003

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1004  mise: a tool is locked without a checksum
       │
       └──▶ `lockfile/issue-1004/mise.lock` locks `node` 24.23.0 for `macos-arm64` without a
            checksum
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1004/mise.lock

       Fix    lock the tool with a checksum
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1004

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1011  mise: a tool uses a forbidden version
       │
       └──▶ Tool `age` in `versions/issue-1011/mise.toml` requests the forbidden version `latest`
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/versions/issue-1011/mise.toml

       Fix    pin the tool to an exact version
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1011

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1012  mise: a tool version cannot be read statically
       │
       └──▶ Tool `age` = `{{ env.AGE_VERSION | default(value='1.3.2') }}` in
            `versions/issue-1012/mise.toml` cannot be read statically because the version is a
            template, which Plumber cannot resolve without running mise
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/versions/issue-1012/mise.toml

       Fix    write the version as a quoted literal
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1012

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1013  mise: a tool is not trusted
       │
       └──▶ Tool `github:cli/cli` in `sources/issue-1013/mise.toml` is `github:cli/cli`, which is
            not a trusted tool
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/sources/issue-1013/mise.toml

       Fix    install the tool from a trusted backend
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1013

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1014  mise: a locked download URL is not a trusted registry
       │
       └──▶ `sources/issue-1014/mise.lock` locks `age` for `linux-x64` from
            `https://downloads.example.com/age/age-v1.3.2-linux-amd64.tar.gz`, which is not a
            trusted registry
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/sources/issue-1014/mise.lock

       Fix    lock the tool from a trusted registry
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1014

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1015  mise: a URL replacement is not trusted
       │
       └──▶ `sources/issue-1015/mise.toml` replaces download URLs with
            `https://hashicorp-mirror.example.com/`, which is not a trusted replacement
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/sources/issue-1015/mise.toml

       Fix    remove the URL replacement, or trust its target
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1015

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1018  mise: a tool is locked without a download URL or checksum
       │
       └──▶ `lockfile/issue-1018/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` with no
            platform, so no download URL or checksum
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1018/mise.lock

       Fix    lock the tool with its download URL and checksum
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1018

  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

 HIGH  ISSUE-1019  mise: a local config is committed
       │
       └──▶ `lockfile/issue-1019/mise.local.toml` is a mise local config committed to the
            repository, so every clone and CI run loads it
            ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/lockfile/issue-1019/mise.local.toml

       Fix    move the local config into mise.toml and stop committing it
       ↳ docs: https://getplumber.io/docs/cli/issues/ISSUE-1019

────────────────────
Score
────────────────────

  ██████╗  Plumber Score  70 / 100  ███████████████████░░░░░░░░░
 ██╔════╝  Status: FAILED (gate blocks at 100 pts)
 ██║
 ██║       Best fix: run mise lock and commit the lockfile.
 ╚██████╗
  ╚═════╝
```

When a new mise check lands, add one directory per new code under the folder of its subject, with a `README.md` giving the commands run, rerun both commands, refresh the outputs in the READMEs and `GITHUB-GITLAB-DIFF.md`, and keep the root compliant.
