# ISSUE-1017: required task skipped

`mise.toml` sets `[settings] task.skip = ["lint"]`. `lint` is inherited from the root, but `mise run lint` here skips it:

```sh
cd tasks/issue-1017/skipped-task
mise trust mise.toml
mise run lint     # [lint] skipping task
```

## Expected finding

```
MED   ISSUE-1017  `tasks/issue-1017/skipped-task/mise.toml` does not declare the required tasks: missing `lint`
```

## Fix

Remove `lint` from `task.skip`.
