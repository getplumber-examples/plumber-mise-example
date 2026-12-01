# ISSUE-1031: required task's directory disabled

`mise.toml` sets `[settings] task.disable_paths = ["../../mise-tasks"]`, the root task directory that holds `test`. mise stops looking there, so `test` is gone for this project:

```sh
cd issue-1031/disabled-dir
mise trust mise.toml
mise tasks ls     # lint only
```

## Expected finding

```
MED   ISSUE-1031  `issue-1031/disabled-dir/mise.toml` does not declare the required tasks: missing `test`
```

## Fix

Remove the path from `task.disable_paths`, or declare `test` in this directory.
