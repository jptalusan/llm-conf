---
name: implement
description: "Implement a piece of work based on a plan, spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the plan, spec or tickets. A plan is usually a `*_PLAN.md` file at the repo root written by `/llm-conf:plan`.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Read the plan thoroughly before writing any code, then implement every step in order. Do not skip steps, defer work as follow-ups, or stop partway. If a step is blocked, resolve the blocker or ask the user. Code follows the `simple-code` and `correct-by-design` skills.

## Acceptance tests

Before writing any code, confirm `git status --porcelain` is empty apart from the plan file. If it is not, stop and ask the user, since later commits would sweep those edits in. Then record the start commit (`git rev-parse HEAD`). Spawn the `llm-conf:tester` agent with `model: sonnet`, in the foreground, with the plan path, the start commit and the job `write`. Keep the agent id the Agent tool returns. Later jobs go to that id with SendMessage, so the tester keeps its context. After each SendMessage, wait for the tester's report before doing anything else. If SendMessage is unavailable or fails, spawn a fresh tester with the plan path, the start commit, the job and its earlier reports.

If the tester reports `BLOCKED`, stop and put its list to the user before writing code, with two choices: supply the missing details, which you add to the plan's Tests section before sending the tester the job `write` again, or build without the tester, which the report records as a deviation. Without the tester, skip every tester step below.

Run the tester's files by path and confirm each test's result matches its report: failing as reported for new behavior, passing for `passes-at-start`. If one does not match, send it back as a dispute.

The test files the tester lists are its own. Never edit, delete, skip or deselect them, including through config, fixtures or markers in files you own. Put your own tests in other files. Your commit subjects never start with `test(`. If you think a tester test is wrong, send the job `dispute` with the test name, the failure output with source lines and quoted code removed (keep the exception line and the test's own lines), and either the plan line it contradicts or the mismatch between reported and observed results. Never send the tester code. If its answer does not settle it, stop and ask the user.

Call the Skill tool with "llm-conf:tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, find every formatter, linter, type checker and test suite the repo uses and run them all. Everything passes before review.

Then loop on review:

1. Commit your work so far with a subject that does not start with `test(`, and confirm `git status --porcelain` is empty. Check `git log --format=%s <start>..HEAD -- <tester files>`, using the file list from the tester's latest report, shows only `test(` subjects; if not, stop and tell the user which of the tester's files you changed. Then call the Skill tool with "llm-conf:code-review", using the start commit as the fixed point and the plan as the spec.
2. If the round has real behavior findings, send the tester the job `findings` with each one written as input, expected and actual, with quoted code and file and line references removed. Wait for its report, then run its files by path and confirm each test's result matches the result line the tester reported: new finding tests fail unless the tester said they already pass, and tightened tests match their reported result.
3. Fix every actionable finding and make the tester's new tests pass. Fix by class: when a finding is one instance of a kind of mistake, fix every instance. If the tester says a finding's new test already passed, re-check that finding and skip it if it is wrong, noting it for the report.
4. Re-run all the checks above, and run the tester's files by path to confirm every one of their tests runs and none is skipped.
5. Return to step 1 for a fresh review. Stop when a round returns only nits (wording, naming or ordering that changes no behaviour). If round 3 still has real findings, stop and put them to the user, and run the fold below only after they settle it.

After the last review round, commit all outstanding work with a subject that does not start with `test(`, and confirm `git status --porcelain` is empty. Then send the tester the job `fold` and wait for its report. If it reports `FAILED`, confirm `git status --porcelain` is empty, then stop and put its output to the user. If the user leaves a round-3 escalation unsettled, fold does not run and the report says so. Otherwise re-run every check above, and use the tester's fold report to confirm every worked example in the plan is still covered by a kept assertion. If a check fails, revert the fold commit with `git revert --no-edit <fold commit>` when there is one, and put the failure to the user. The tester's ownership of its files ends here.

Call the Skill tool with "llm-conf:report" to summarise the work, including any deviations from the plan.

Commit your work to the current branch.
