# ISSUE-1017: required task's directory disabled

`mise.toml` sets `[settings] task.disable_paths = ["../../../mise-tasks"]`, the root task directory that holds `test`. mise stops looking there, so `test` is gone for this project:

```sh
cd tasks/issue-1017/disabled-dir
mise trust mise.toml
mise tasks ls     # lint only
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
MED   ISSUE-1017  mise: a project misses required tasks
      `tasks/issue-1017/disabled-dir/mise.toml` does not declare the required tasks: missing `test`
      ↳ at tasks/issue-1017/disabled-dir/mise.toml
```

### Remote (GitHub)

```
MED   ISSUE-1017  mise: a project misses required tasks
      `tasks/issue-1017/disabled-dir/mise.toml` does not declare the required tasks: missing `test`
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/tasks/issue-1017/disabled-dir/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../../GITHUB-GITLAB-DIFF.md#tasksissue-1017disabled-dir).

## Fix

Remove the path from `task.disable_paths`, or declare `test` in this directory.
