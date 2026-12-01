# plumber-mise-example

Fixture for Plumber's mise checks (control `packageManagersMustBeCompliant`, issue codes in the 10xx block, getplumber/plumber#254). The user runs it locally and as an e2e test after every change to those checks.

## Invariants

- The root is compliant: Plumber reports nothing for it.
- One `issue-NNNN/` directory per issue code. Each breaks exactly one rule and produces exactly ISSUE-NNNN. When a code has several cases, the directory holds one subdirectory per case (`issue-1031/skipped-task/`), each producing ISSUE-NNNN once, plus a `README.md` with the table of cases.
- `exempt-path/` holds a config with no lockfile and is listed in `exemptPaths`: it must produce nothing. It's the check that `exemptPaths` works.
- `.plumber.yaml` options are global, so every directory meets all of them except the rule it is there to break.
- Every `mise.lock` comes from a real `mise lock` (mise is installed with brew). A defect that `mise lock` can't produce is a hand edit on top of its output, and that directory's `README.md` names the edited line.
- Every directory has a `README.md`: what's wrong, the exact commands run, the expected finding, the fix. The root `README.md` holds the table of directories and the "Root lockfile" section.

## Adding a check

1. Read the plumber PR: its new issue codes, its Rego messages, and any new `mise:` options in `defaultConfig/.plumber.yaml`.
2. Turn on the new options in `.plumber.yaml`. If they make the root or an existing directory fail, fix that directory first, so every invariant still holds.
3. For each new code, create `issue-NNNN/` with a `mise.toml`, then run there:
   ```sh
   mise trust mise.toml
   mise lock --platform linux-x64,macos-arm64
   ```
   Apply the hand edit if one is needed, and write the directory's `README.md` in the shape of the existing ones.
4. Add the row to the root `README.md` table and update its finding count.
5. Build the plumber branch (`make build`), then run it from this repo's root:
   ```sh
   PLUMBER_DISABLE_GITHUB_API=1 <plumber-checkout>/plumber analyze --controls packageManagersMustBeCompliant
   ```
   Done when the root has no finding and every `issue-*` directory has exactly its own code, with a path under that directory.
6. Commit, push to `main`, and check that the CI run (`mise install --locked` on the root) is green.

## mise behavior to know

- A parent directory's tasks are available in every subdirectory, so the root's `lint` and `test` reach every `issue-*` directory. A subdirectory only loses one through its own `[settings] task.skip` (`mise run` skips it) or `task.disable_paths` (mise stops reading that task directory).

- `mise lock` in a subdirectory locks only that directory's config, into its own `mise.lock`.
- `mise lock` writes a lockfile even when the config sets `lockfile = false`.
- `mise lock` never locks tools that only `.tool-versions` declares (which is what ISSUE-1008 reports).
- A fuzzy request (`node = "24"`) resolves to the newest release on each run, so a fresh `mise lock` can bump versions. The `Expected finding` lines in the READMEs quote the version, so update them when they change.
