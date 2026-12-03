---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask. If a blocker is unfinished (its code is in no branch you can merge), ask right then, before reading further. Read the ticket's section headed exactly `## PR` (when it points at another ticket's, read that one): the PR's base branch and every ticket in it.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Verify with the fast checks: run the single unit-test files you touched while implementing, and those files plus typechecking before each commit. Leave the full unit-test suite to whatever already runs it before merge: the repo's PR CI or a pre-push hook (it runs at push). With neither, run it once at the end. When you break code on purpose to prove a test catches it, try two or three core decisions and stop each run at its first failure. Save test output to a file outside the repo and read that instead of re-running. End-to-end (Playwright) runs happen when the user schedules them.

Commit your work to the current branch, one commit per kind of change. If the branch is stacked on another draft PR's branch, merge that branch again first, since it may have moved. Put what the reviewer and later sessions need in the commit message body: facts confirmed against the live server, and decisions taken without asking.

Push, then open this branch's PR as a draft, or update its PR if one is open:
- Base: the `## PR` base branch; with no section, ask.
- Body: the repo's PR template. Under its related-issues section, keep a checklist of every ticket on the `## PR` list. Re-read the body just before editing, then tick this ticket and change only what this ticket touched. With no section, list this ticket alone and say so in your final report.

When this ticket ticks the last box, review the whole PR: spawn one sub-agent with a fresh context window (not a fork) that calls the Skill tool with "code-review" and posts its report as a PR comment. Fixed point: `origin/<base>`, or the lower branch when this branch is stacked on an unmerged PR. Brief it with only the repo path, the fixed point, the tickets on the list and the PR number.

While boxes remain unticked, leave the PR a draft. With no `## PR` section, review as if the list held this ticket alone, and leave the PR a draft. Report the PR link, draft or ready, the unticked tickets, and the review comment's link. The user picks which findings to fix; once those fixes are pushed, mark the PR ready (`gh pr ready`).
