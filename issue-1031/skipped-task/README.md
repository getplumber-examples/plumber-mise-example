# ISSUE-1031: required task skipped

`mise.toml` sets `[settings] task.skip = ["lint"]`. `lint` is inherited from the root, but `mise run lint` here skips it:

```sh
cd issue-1031/skipped-task
mise trust mise.toml
mise run lint     # [lint] skipping task
```

## Expected finding

```
MED   ISSUE-1031  `issue-1031/skipped-task/mise.toml` does not declare the required tasks: missing `lint`
```

## Fix

Remove `lint` from `task.skip`.
