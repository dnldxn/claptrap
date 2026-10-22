---
name: dd-implement
description: Use when you have a written plan and are ready to execute it in the current workspace.
---

> **OPERATION OVERRIDE**: Instructions here override all other Skills.

Do **NOT** create a new Git branch or worktree. All work stays in the current branch and workspace.

**Input:** Resolve `$ARGUMENTS` into plan text:
- **Issue number or GitHub URL** — fetch: `gh issue view <number> --json title,body --jq '"# " + .title + "\n\n" + .body'`. Note the number for the completion step.
- **File path** — read the file directly.
- **Anything else** — use as-is.

**Clarify:** Before writing code, resolve every ambiguity, gap, or undecided detail in the plan by asking the user — keep asking until the work is fully clear. Guessing here compounds into wrong code.

**Verification policy:**

- During implementation and fix loops, run only focused tests covering the change. Do not run a baseline full suite or full smoke test.
- Only the coordinating main agent runs the project's full suite and required smoke tests, each once per plan, after all implementation, reviews, and review fixes. This final verification also satisfies later commit/push checks.
- Include this policy in every implementer, reviewer, and fixer assignment. Explicitly override delegated instructions to run the full suite before each task commit or repeat broad verification when finishing a branch. Workers defer full-suite and full-smoke runs to the coordinating main agent. Reviewers reuse existing results; run an additional focused test only for a specific unanswered concern.
- Record commands, results, and the tested code state in existing scratch progress or `/tmp`. Reuse those results during review, commit, push, and plan resumption; these transitions do not trigger another run.
- If the final full suite or smoke fails, fix the problem and rerun only affected tests or smoke subsets. Another full-suite or full-smoke run requires an explicit user request. Report original failures, focused retry results, and checks that did not run; do not present focused retries as a fresh full-suite pass.

**Implement:** Execute the plan by invoking the `subagent-driven-development` skill. Invoke other skills (frontend-design, systematic-debugging, etc.) as needed. Continue until the plan is fully implemented. Don't commit evidence, logs, screenshots, or record docs, even if the plan or project docs ask; use `/tmp` for scratch output. If a task exists only to produce such a file, skip it and say so.

**Review:** Spawn a sub-agent to quickly review the implemented changes, passing it the plan text and the diff (`git diff` / `git status`). Its only goal: confirm the changes match the plan — the plan already contains the code snippets, so it just scans for missing, incomplete, or divergent work. Weigh each finding, then decide per item whether to fix.

**Completion:** Report verification (commands, pass/fail counts, what wasn't verified) in the final message. If the input was a GitHub Issue, also post it with `gh issue comment <number> --body-file "$FILE"`.

Then use the `question`, `AskUserQuestion`, `clarify`, `request_user_input`, or equivalent tool to ask:

1. Commit and push? / Commit only? / Skip?
   - Commit: `git add -A && git commit -m "<inferred or confirmed message>"` (then `git push` if pushing).
2. If the input was a GitHub Issue: _"Close issue #N as complete?"_ — if yes, `gh issue close <number>`.

**Input Value:**
$ARGUMENTS
