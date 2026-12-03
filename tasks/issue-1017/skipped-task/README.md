# ISSUE-1017: required task skipped

`mise.toml` sets `[settings] task.skip = ["lint"]`. `lint` is inherited from the root, but `mise run lint` here skips it:

```sh
cd tasks/issue-1017/skipped-task
mise trust mise.toml
mise run lint     # [lint] skipping task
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
      `tasks/issue-1017/skipped-task/mise.toml` does not declare the required tasks: missing `lint`
      ↳ at tasks/issue-1017/skipped-task/mise.toml
```

### Remote (GitHub)

```
MED   ISSUE-1017  mise: a project misses required tasks
      `tasks/issue-1017/skipped-task/mise.toml` does not declare the required tasks: missing `lint`
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/tasks/issue-1017/skipped-task/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../../GITHUB-GITLAB-DIFF.md#tasksissue-1017skipped-task).

## Fix

Remove `lint` from `task.skip`.
