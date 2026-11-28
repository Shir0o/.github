# AGENTS.md

Behavioral guidelines to maximize code quality, prevent regressions, and minimize context/token cost.

---

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 5. Screen Captures and Verification

**Screenshots only for visual changes (1–2 of final state). Never record video. Skip captures for logic.**

- **Logic-only tasks**: Skip all captures and app launches altogether. Verify locally through compiler/type checks, linting, and static analysis. Offload full test suites and coverage runs to GitHub CI.
- **Visual changes (shapes, effects, UI)**:
  - Take **1–2 screenshots of the final state only** to confirm what changed on screen.
  - **No videos or screen recordings**, and do not capture every combination or intermediate state.
  - The user performs a short manual playtest at milestones (e.g. after a ticket lands), rather than agents recording or continuously running the app.

## 6. CPU Conservation & GitHub CI Test Delegation

**Do not run full test suites locally. Let GitHub CI handle tests.**

Running comprehensive test suites locally consumes excessive CPU, triggers thermal throttling, and wastes local cycles. All repositories run full test matrices in GitHub Actions CI:
- **No full test runs locally**: Do not run full test suites (e.g. `flutter test`, `npm test`, `jest`, `pytest`, `cargo test`, `go test`, or coverage runs) locally before opening a pull request.
- **Lightweight local gates only**: Local verification prior to pushing is strictly limited to fast static checks: typechecking (`tsc --noEmit`, `flutter analyze`), linting (`eslint`, `dart analyze`), and formatting checks.
- **Targeted single tests during TDD**: If writing a unit test for a bug reproduction or new seam, you may execute *only that specific test file* if strictly needed to verify behavior. Never execute the broader suite.
- **Push and let CI verify**: Push the branch, open the PR, and monitor GitHub Actions (`gh pr checks <pr> --watch`). If and only if CI fails, inspect the failing job log and fix the targeted issue.
- **Sequential execution for any local heavy tasks**: Any remaining required local heavy tasks (e.g. build steps or code generators) must strictly run sequentially (`cmd1 && cmd2`), never concurrently.

## 7. Legal & Regulatory Compliance (US & California)

**Prevent statutory exposure before writing or shipping features.**
See full standards in [Shir0o/.github/docs/standards/legal-compliance.md](https://github.com/Shir0o/.github/blob/main/docs/standards/legal-compliance.md).

Before introducing new features, enforce these gates:
- **COPPA (Age Gating)**: If collecting personal info or public user sign-ups, require a neutral age check. Never collect PII from under-13 users without parental consent.
- **CIPA / Wiretapping (Session Replay)**: Do not add session recording/replay scripts (Clarity, FullStory, LogRocket) without explicit opt-in. Mask all input fields at the capture layer.
- **CAN-SPAM (Emails)**: Every email template must include a valid physical postal address and a working 1-click unsubscribe/opt-out mechanism.
- **California ARL (Subscriptions)**: Auto-renewal terms, recurring price, and cancel instructions must appear right next to the checkout/subscribe button.
- **Privacy & CDNs (Google Fonts)**: Self-host web fonts and static resources locally; do not link remote `fonts.googleapis.com` CDNs that leak user IP addresses.
- **DMCA Safe Harbor**: If hosting user-generated uploads, ensure designated DMCA agent details and takedown procedures are in place.

## 8. Multi-Repo & Environment Conventions

- **Organization Standards**: Canonical org templates, rulesets, and DevOps tooling live at `~/.github-repo/` (not `~/.github/`).
- **Reactive Wakeup**: After dispatching background tasks or long-running CI watches, stop calling tools. Never poll `manage_task status` in a loop; the environment notifies upon completion.
- **GitHub Apps vs Workflows**: Copilot Code Review and org-level automated scans are GitHub App / repository settings, not in-repo `.github/workflows/` YAML files. Do not grep workflows to disable them.
- **Squash-Merge on Protected Branches**: When merging approved automated chore PRs on repos with branch protection rulesets, use `gh pr merge <num> --squash --admin --delete-branch`.
- **OpenCode Delegation**: You can utilize `opencode` on this machine to delegate tasks with the latest DeepSeek Flash model (e.g. `opencode run -m opencode-go/deepseek-v4.1-flash --auto "<prompt>"`; check `opencode models` for the latest `deepseek-*-flash`).

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, zero regulatory compliance gaps, zero video recordings or superfluous captures, and clarifying questions come before implementation rather than after mistakes.

