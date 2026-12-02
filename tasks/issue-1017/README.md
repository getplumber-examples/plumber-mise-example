# ISSUE-1017: required tasks missing

`.plumber.yaml` requires `[lint, test]`. The root declares both (`[tasks.lint]` in `mise.toml`, the executable `mise-tasks/test`), and mise makes a parent's tasks available in every subdirectory, so every other directory of this repo passes.

A subdirectory can only lose an inherited task through its own settings, which is what the two cases here do. Each is a mise project of its own and gives exactly one ISSUE-1017.

| Case | What hides the task | Expected finding |
| :--- | :--- | :--- |
| [`skipped-task/`](skipped-task/) | `task.skip = ["lint"]`: `mise run lint` prints `[lint] skipping task` | missing `lint` |
| [`disabled-dir/`](disabled-dir/) | `task.disable_paths = ["../../../mise-tasks"]`: `mise tasks ls` no longer lists `test` | missing `test` |

Neither config declares tools, so neither needs a lockfile.
