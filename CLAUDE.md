# plumber-mise-example

Fixture for Plumber's mise checks (control `mise-en-place`, issue codes in the 10xx block, getplumber/plumber#254 and #678). The user runs it locally and as an e2e test after every change to those checks.

## Invariants

- The root is compliant: Plumber reports nothing for it.
- Codes are numbered in sequence and each has a subject (the check that raises it). One folder per subject (`lockfile/`, `presence/`, `versions/`, `sources/`, `tasks/`), and inside it one `issue-NNNN/` directory per issue code. Each breaks exactly one rule and produces exactly ISSUE-NNNN. When a code has several cases, the directory holds one subdirectory per case (`tasks/issue-1017/skipped-task/`), each producing ISSUE-NNNN once, plus a `README.md` with the table of cases.
- `presence/issue-1010/` is the one exception: ISSUE-1010 covers a whole repository with no mise config, so this repository can't produce it. Its `README.md` says how to see it elsewhere.
- `versions/issue-1012/` is the other exception: Plumber can't match a templated version to a lock entry, so it gives ISSUE-1003 next to ISSUE-1012. Its `README.md` says so.
- `exempt-path/` holds a config with no lockfile and one that is not valid TOML, and is listed in `exemptPaths`: it must produce nothing, and the run must not stop. It's the check that `exemptPaths` works. A mise file that can't be read outside an exempt path stops the run with an error, so no fixture holds one.
- `.plumber.yaml` options are global, so every directory meets all of them except the rule it is there to break.
- Every `mise.lock` comes from a real `mise lock` (mise is installed with brew). A defect that `mise lock` can't produce is a hand edit on top of its output, and that directory's `README.md` names the edited line.
- Every directory has a `README.md`: what's wrong, the exact commands run, the expected finding, the fix. The root `README.md` holds the table of directories and the "Root lockfile" section.

## Adding a check

1. Read the plumber PR: its new issue codes, its Rego messages, and any new `mise:` options in `defaultConfig/.plumber.yaml`.
2. Turn on the new options in `.plumber.yaml`. If they make the root or an existing directory fail, fix that directory first, so every invariant still holds.
3. For each new code, create `<subject>/issue-NNNN/` with a `mise.toml`, then run there:
   ```sh
   mise trust mise.toml
   mise lock --platform linux-x64,macos-arm64
   ```
   Apply the hand edit if one is needed, and write the directory's `README.md` in the shape of the existing ones.
4. Add the row to the root `README.md` table and update its finding count.
5. Build the plumber branch (`make build`), then run it from this repo's root, once locally and once remotely (after the push of step 6, so the remote run sees the new files):
   ```sh
   <plumber-checkout>/plumber analyze --controls mise-en-place
   <plumber-checkout>/plumber analyze https://github.com/getplumber-examples/plumber-mise-example --controls mise-en-place
   <plumber-checkout>/plumber analyze https://gitlab.com/getplumber/examples/plumber-mise-example --controls mise-en-place
   ```
   Done when the root has no finding and every `issue-*` directory has exactly its own code, with a path under that directory, in every run.
6. Commit, push to `main`, and check that the CI run (`mise install --locked` on the root) is green.
7. Refresh the outputs: each `README.md` holds the real local and remote output for its directory (the GitHub copy shows the GitHub remote run, the GitLab copy the GitLab one), and `GITHUB-GITLAB-DIFF.md`, identical in both copies, compares the two hosts directory by directory.

## mise behavior to know

- A parent directory's tasks are available in every subdirectory, so the root's `lint` and `test` reach every `issue-*` directory. A subdirectory only loses one through its own `[settings] task.skip` (`mise run` skips it) or `task.disable_paths` (mise stops reading that task directory).

- `mise lock` in a subdirectory locks only that directory's config, into its own `mise.lock`.
- `mise lock` writes a lockfile even when the config sets `lockfile = false`.
- `mise lock` never locks tools that only `.tool-versions` declares (which is what ISSUE-1009 reports).
- A fuzzy request (`node = "24"`) resolves to the newest release on each run, so a fresh `mise lock` can bump versions. The `Expected finding` lines in the READMEs quote the version, so update them when they change.
