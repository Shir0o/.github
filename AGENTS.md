# AGENTS.md

Behavioral guidelines: small verified diffs, cheap tool calls.

---

## 1. Think Before Coding

Surface assumptions, tradeoffs, and multiple interpretations before implementing. If a simpler approach exists or requirements are unclear, stop and ask.

## 2. Simplicity & Surgical Changes

- Write the minimum code that solves the problem—no speculative features, premature abstractions, or unrequested configurability.
- Touch only what the request requires; clean up orphans your edits create, and leave unrelated code and dead code untouched.

## 3. Goal-Driven Execution

Define a verifiable check for each step (e.g., reproducing test, static check, or expected output) and loop until verified.

## 4. Screen Captures & Verification

- **Logic-only tasks**: Skip captures and app launches; verify via static checks and CI.
- **Visual changes**: Capture **1–2 final-state screenshots only**; skip video recordings and intermediate combinations.

## 5. CPU Conservation & CI Delegation

- **No heavy local builds or full test suites**: Never run CPU/RAM-intensive builds or full suites locally (`./gradlew`, `gradle`, `flutter build`, `flutter test`, `xcodebuild`, `npm test`, `pytest`, `jest`, `vitest`, `cargo build`) unless the user explicitly asks for a local artifact. Offload to `ssh ubuntu-air` or push to a PR and let GitHub CI validate.
- **Remote offload (`ssh ubuntu-air`)**: Delegate CPU/RAM-intensive operations (full test suites, builds) over SSH to `ubuntu-air` (`twang@192.168.1.163`, configured in `~/.ssh/config`) when needed instead of running them locally.
- **Local gates are lightweight static checks only**: `flutter analyze`, `dart analyze`, `tsc --noEmit`, `eslint`, and formatting may run locally; during TDD, a local test command names at most one test file, then push.
- **CI is the gate**: push the branch, open the PR, watch `gh pr checks <pr> --watch`, and fix from the failing job log.
- **Sequential heavy tasks**: If the user explicitly requests local builds or code generators, chain them sequentially (`cmd1 && cmd2`) rather than running in parallel.

## 6. Legal & Regulatory Compliance

Before adding user sign-ups (COPPA), analytics/session replay (CIPA), emails (CAN-SPAM), subscriptions (CA ARL), external web fonts, or user uploads (DMCA), read and enforce [legal-compliance.md](https://github.com/Shir0o/.github/blob/main/docs/standards/legal-compliance.md).

## 7. Multi-Repo & Environment Conventions

- **Organization Standards**: Canonical templates, rulesets, and DevOps tooling live at `~/.github-repo/` (not `~/.github/`).
- **Waiting**: start the watch (`gh pr checks <pr> --watch`, `gh run watch`, or a background task), end the turn, and resume on the completion wakeup. Silence is the default until it arrives.
- **Working directory**: pass the target directory as the tool's `workdir`, or use `git -C <dir>`; a command begins with the program, never `cd`.
- **File queries**: `read`, `grep`, and `glob` answer file questions. `awk`, `head`, `tail`, `ugrep`, `sed -n`, and `python3 -c` are shell, so move file queries into a native call or a script file (which also handles filenames with spaces and avoids Claude Desktop `cc-plugin-privacy` Bash blocks).
- **Commit headers**: one `type(scope): summary` line under 72 characters, imperative, no trailing period.
- **PR Merging (`Shir0o/*`)**: Auto-merge is disabled on `Shir0o/*`. Wait for green CI (`gh pr checks <pr> --watch`), merge with `gh pr merge <num> --squash --admin --delete-branch`, and prune stale worktrees (`git worktree prune`).
- **Active Repos Only**: In multi-repo sweeps, filter via `gh repo list Shir0o --no-archived --limit 200 --json nameWithOwner --jq '.[].nameWithOwner'` so archived repos are skipped.
- **Interactive OAuth / Cloud Console**: Hand off a concise manual checklist or `gcloud` CLI command instead of retrying headless/CDP browser sign-in.
- **GitHub Apps vs Workflows**: Copilot Code Review and org-level automated scans are GitHub App/repo settings, not `.github/workflows/` YAML files.
- **OpenCode Delegation**: Delegate heavy coding tasks with `opencode run -m opencode-go/deepseek-v4.1-flash --auto "<prompt>"` (check `opencode models` for the latest `deepseek-*-flash`; add `--archived` for scripted/CI runs).
