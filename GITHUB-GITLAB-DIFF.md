# GitHub / GitLab diff

This repository lives on [GitHub](https://github.com/getplumber-examples/plumber-mise-example) and on [GitLab](https://gitlab.com/getplumber/examples/plumber-mise-example) with the same files, apart from the CI file. Both copies hold this same file, which compares what Plumber reports on each host, directory by directory.

Plumber was built from getplumber/plumber#681 (`feature/254-mise-remote`, commit 8d1dcbe). Each run was made from the root of a clone of `main` (GitHub 6299e8d, GitLab 1fa9481) on 2026-12-03:

```sh
# gh-local: in a clone of the GitHub repository
plumber analyze --controls mise-en-place
# gl-local: in a clone of the GitLab repository
plumber analyze --controls mise-en-place
# gh-remote: through the GitHub API
plumber analyze https://github.com/getplumber-examples/plumber-mise-example --controls mise-en-place
# gl-remote: through the GitLab API
plumber analyze https://gitlab.com/getplumber/examples/plumber-mise-example --controls mise-en-place
```

Findings: gh-local 20, gl-local 20, gh-remote 20, gl-remote 20.

Findings are compared as `CODE  path  message`, with the path inside the repository: the `at` line points to an absolute path in the clone for a local run, and to a link for a remote run. The link form also differs by host (GitHub links to the branch, `blob/main/...`, GitLab to the commit, `-/blob/1fa9481.../...`). That is the only difference between the outputs, so the diffs below leave it out.

| Directory | Findings | Local diff | Remote diff |
| :--- | ---: | :--- | :--- |
| [`(root)`](#root) | 0 | none | none |
| [`exempt-path`](#exempt-path) | 0 | none | none |
| [`lockfile/issue-1001`](#lockfileissue-1001) | 1 | none | none |
| [`lockfile/issue-1002`](#lockfileissue-1002) | 1 | none | none |
| [`lockfile/issue-1003`](#lockfileissue-1003) | 1 | none | none |
| [`lockfile/issue-1004`](#lockfileissue-1004) | 1 | none | none |
| [`lockfile/issue-1005`](#lockfileissue-1005) | 1 | none | none |
| [`lockfile/issue-1006`](#lockfileissue-1006) | 1 | none | none |
| [`lockfile/issue-1007`](#lockfileissue-1007) | 1 | none | none |
| [`lockfile/issue-1008`](#lockfileissue-1008) | 1 | none | none |
| [`lockfile/issue-1009`](#lockfileissue-1009) | 1 | none | none |
| [`lockfile/issue-1018`](#lockfileissue-1018) | 1 | none | none |
| [`lockfile/issue-1019`](#lockfileissue-1019) | 1 | none | none |
| [`presence/issue-1010`](#presenceissue-1010) | 0 | none | none |
| [`sources/issue-1013`](#sourcesissue-1013) | 1 | none | none |
| [`sources/issue-1014`](#sourcesissue-1014) | 1 | none | none |
| [`sources/issue-1015`](#sourcesissue-1015) | 1 | none | none |
| [`sources/issue-1016`](#sourcesissue-1016) | 1 | none | none |
| [`tasks/issue-1017`](#tasksissue-1017) | 0 | none | none |
| [`tasks/issue-1017/disabled-dir`](#tasksissue-1017disabled-dir) | 1 | none | none |
| [`tasks/issue-1017/skipped-task`](#tasksissue-1017skipped-task) | 1 | none | none |
| [`versions/issue-1011`](#versionsissue-1011) | 1 | none | none |
| [`versions/issue-1012`](#versionsissue-1012) | 2 | none | none |

## (root)

Local (GitHub clone vs GitLab clone): no difference.

```
(no finding on either host)
```

Remote (GitHub API vs GitLab API): no difference.

```
(no finding on either host)
```

## exempt-path

Local (GitHub clone vs GitLab clone): no difference.

```
(no finding on either host)
```

Remote (GitHub API vs GitLab API): no difference.

```
(no finding on either host)
```

## lockfile/issue-1001

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1001  lockfile/issue-1001/mise.toml  `lockfile/issue-1001/mise.toml` declares tools but its lockfile `lockfile/issue-1001/mise.lock` is not committed
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1001  lockfile/issue-1001/mise.toml  `lockfile/issue-1001/mise.toml` declares tools but its lockfile `lockfile/issue-1001/mise.lock` is not committed
```

## lockfile/issue-1002

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1002  lockfile/issue-1002/mise.toml  `lockfile/issue-1002/mise.toml` turns mise lockfiles off with `lockfile = false`
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1002  lockfile/issue-1002/mise.toml  `lockfile/issue-1002/mise.toml` turns mise lockfiles off with `lockfile = false`
```

## lockfile/issue-1003

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1003  lockfile/issue-1003/mise.toml  Tool `age` = `1.3.2` in `lockfile/issue-1003/mise.toml` has no entry in `lockfile/issue-1003/mise.lock`
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1003  lockfile/issue-1003/mise.toml  Tool `age` = `1.3.2` in `lockfile/issue-1003/mise.toml` has no entry in `lockfile/issue-1003/mise.lock`
```

## lockfile/issue-1004

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1004  lockfile/issue-1004/mise.lock  `lockfile/issue-1004/mise.lock` locks `node` 24.23.0 for `macos-arm64` without a checksum
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1004  lockfile/issue-1004/mise.lock  `lockfile/issue-1004/mise.lock` locks `node` 24.23.0 for `macos-arm64` without a checksum
```

## lockfile/issue-1005

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1005  lockfile/issue-1005/mise.lock  `lockfile/issue-1005/mise.lock` locks `age` 1.3.2 for `linux-x64` with provenance `minisign`, which is not trusted
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1005  lockfile/issue-1005/mise.lock  `lockfile/issue-1005/mise.lock` locks `age` 1.3.2 for `linux-x64` with provenance `minisign`, which is not trusted
```

## lockfile/issue-1006

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1006  lockfile/issue-1006/mise.lock  `lockfile/issue-1006/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` for `linux-x64` without provenance
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1006  lockfile/issue-1006/mise.lock  `lockfile/issue-1006/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` for `linux-x64` without provenance
```

## lockfile/issue-1007

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1007  lockfile/issue-1007/mise.lock  `lockfile/issue-1007/mise.lock` does not lock `node` 24.23.0 for `macos-arm64`
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1007  lockfile/issue-1007/mise.lock  `lockfile/issue-1007/mise.lock` does not lock `node` 24.23.0 for `macos-arm64`
```

## lockfile/issue-1008

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1008  lockfile/issue-1008/mise.lock  `lockfile/issue-1008/mise.lock` uses lockfile format 4, older than the required format 5
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1008  lockfile/issue-1008/mise.lock  `lockfile/issue-1008/mise.lock` uses lockfile format 4, older than the required format 5
```

## lockfile/issue-1009

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1009  lockfile/issue-1009/.tool-versions  `lockfile/issue-1009/.tool-versions` declares `shellcheck`, which mise reads but never locks
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1009  lockfile/issue-1009/.tool-versions  `lockfile/issue-1009/.tool-versions` declares `shellcheck`, which mise reads but never locks
```

## lockfile/issue-1018

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1018  lockfile/issue-1018/mise.lock  `lockfile/issue-1018/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` with no platform, so no download URL or checksum
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1018  lockfile/issue-1018/mise.lock  `lockfile/issue-1018/mise.lock` locks `age` 1.3.2 from `aqua:FiloSottile/age` with no platform, so no download URL or checksum
```

## lockfile/issue-1019

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1019  lockfile/issue-1019/mise.local.toml  `lockfile/issue-1019/mise.local.toml` is a mise local config committed to the repository, so every clone and CI run loads it
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1019  lockfile/issue-1019/mise.local.toml  `lockfile/issue-1019/mise.local.toml` is a mise local config committed to the repository, so every clone and CI run loads it
```

## presence/issue-1010

Local (GitHub clone vs GitLab clone): no difference.

```
(no finding on either host)
```

Remote (GitHub API vs GitLab API): no difference.

```
(no finding on either host)
```

## sources/issue-1013

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1013  sources/issue-1013/mise.toml  Tool `github:cli/cli` in `sources/issue-1013/mise.toml` is `github:cli/cli`, which is not a trusted tool
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1013  sources/issue-1013/mise.toml  Tool `github:cli/cli` in `sources/issue-1013/mise.toml` is `github:cli/cli`, which is not a trusted tool
```

## sources/issue-1014

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1014  sources/issue-1014/mise.lock  `sources/issue-1014/mise.lock` locks `age` for `linux-x64` from `https://downloads.example.com/age/age-v1.3.2-linux-amd64.tar.gz`, which is not a trusted registry
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1014  sources/issue-1014/mise.lock  `sources/issue-1014/mise.lock` locks `age` for `linux-x64` from `https://downloads.example.com/age/age-v1.3.2-linux-amd64.tar.gz`, which is not a trusted registry
```

## sources/issue-1015

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1015  sources/issue-1015/mise.toml  `sources/issue-1015/mise.toml` replaces download URLs with `https://hashicorp-mirror.example.com/`, which is not a trusted replacement
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1015  sources/issue-1015/mise.toml  `sources/issue-1015/mise.toml` replaces download URLs with `https://hashicorp-mirror.example.com/`, which is not a trusted replacement
```

## sources/issue-1016

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1016  sources/issue-1016/mise.toml  Tool `github:FiloSottile/age` in `sources/issue-1016/mise.toml` sets `platforms.linux-x64.url` to `https://github.com/FiloSottile/age/releases/download/v{{ version }}/age-v{{ version }}-linux-amd64.tar.gz`, which is not a trusted option
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1016  sources/issue-1016/mise.toml  Tool `github:FiloSottile/age` in `sources/issue-1016/mise.toml` sets `platforms.linux-x64.url` to `https://github.com/FiloSottile/age/releases/download/v{{ version }}/age-v{{ version }}-linux-amd64.tar.gz`, which is not a trusted option
```

## tasks/issue-1017

Local (GitHub clone vs GitLab clone): no difference.

```
(no finding on either host)
```

Remote (GitHub API vs GitLab API): no difference.

```
(no finding on either host)
```

## tasks/issue-1017/disabled-dir

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1017  tasks/issue-1017/disabled-dir/mise.toml  `tasks/issue-1017/disabled-dir/mise.toml` does not declare the required tasks: missing `test`
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1017  tasks/issue-1017/disabled-dir/mise.toml  `tasks/issue-1017/disabled-dir/mise.toml` does not declare the required tasks: missing `test`
```

## tasks/issue-1017/skipped-task

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1017  tasks/issue-1017/skipped-task/mise.toml  `tasks/issue-1017/skipped-task/mise.toml` does not declare the required tasks: missing `lint`
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1017  tasks/issue-1017/skipped-task/mise.toml  `tasks/issue-1017/skipped-task/mise.toml` does not declare the required tasks: missing `lint`
```

## versions/issue-1011

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1011  versions/issue-1011/mise.toml  Tool `age` in `versions/issue-1011/mise.toml` requests the forbidden version `latest`
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1011  versions/issue-1011/mise.toml  Tool `age` in `versions/issue-1011/mise.toml` requests the forbidden version `latest`
```

## versions/issue-1012

Local (GitHub clone vs GitLab clone): no difference.

```
ISSUE-1003  versions/issue-1012/mise.toml  Tool `age` in `versions/issue-1012/mise.toml` cannot be matched to `versions/issue-1012/mise.lock` because the version is a template, which Plumber cannot resolve without running mise
ISSUE-1012  versions/issue-1012/mise.toml  Tool `age` = `{{ env.AGE_VERSION | default(value='1.3.2') }}` in `versions/issue-1012/mise.toml` cannot be read statically because the version is a template, which Plumber cannot resolve without running mise
```

Remote (GitHub API vs GitLab API): no difference.

```
ISSUE-1003  versions/issue-1012/mise.toml  Tool `age` in `versions/issue-1012/mise.toml` cannot be matched to `versions/issue-1012/mise.lock` because the version is a template, which Plumber cannot resolve without running mise
ISSUE-1012  versions/issue-1012/mise.toml  Tool `age` = `{{ env.AGE_VERSION | default(value='1.3.2') }}` in `versions/issue-1012/mise.toml` cannot be read statically because the version is a template, which Plumber cannot resolve without running mise
```
