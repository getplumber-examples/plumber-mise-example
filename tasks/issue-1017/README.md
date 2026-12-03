# ISSUE-1017: required tasks missing

`.plumber.yaml` requires `[lint, test]`. The root declares both (`[tasks.lint]` in `mise.toml`, the executable `mise-tasks/test`), and mise makes a parent's tasks available in every subdirectory, so every other directory of this repo passes.

A subdirectory can only lose an inherited task through its own settings, which is what the two cases here do. Each is a mise project of its own and gives exactly one ISSUE-1017.

| Case | What hides the task | Expected finding |
| :--- | :--- | :--- |
| [`skipped-task/`](skipped-task/) | `task.skip = ["lint"]`: `mise run lint` prints `[lint] skipping task` | missing `lint` |
| [`disabled-dir/`](disabled-dir/) | `task.disable_paths = ["../../../mise-tasks"]`: `mise tasks ls` no longer lists `test` | missing `test` |

Neither config declares tools, so neither needs a lockfile.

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
MED   ISSUE-1017  mise: a project misses required tasks
      `tasks/issue-1017/skipped-task/mise.toml` does not declare the required tasks: missing `lint`
      ↳ at tasks/issue-1017/skipped-task/mise.toml
```

### Remote (GitHub)

```
MED   ISSUE-1017  mise: a project misses required tasks
      `tasks/issue-1017/disabled-dir/mise.toml` does not declare the required tasks: missing `test`
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/tasks/issue-1017/disabled-dir/mise.toml
MED   ISSUE-1017  mise: a project misses required tasks
      `tasks/issue-1017/skipped-task/mise.toml` does not declare the required tasks: missing `lint`
      ↳ at https://github.com/getplumber-examples/plumber-mise-example/blob/main/tasks/issue-1017/skipped-task/mise.toml
```

Compared with the GitLab copy: [`GITHUB-GITLAB-DIFF.md`](../../GITHUB-GITLAB-DIFF.md#tasksissue-1017).
