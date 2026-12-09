---
name: implement-spec
description: "Implement a ticketed spec, including required documentation."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph, then read the shared [test policy](../tdd/TEST-POLICY.md). Carry the documented development stage (default: unstable), agreed seams, and retained test scope through the graph. All tickets share one project-wide budget: 15% is the ideal test-code upper bound and 30% is the hard limit.

   Read any linked source plan and collect its documentation deliverables. Even when a plan or ticket has no documentation entry, inspect existing project docs directly affected by the work. For each update, record the target, change, owner, and verification criterion. Reuse existing assignments. If a shared update has no owner, assign one and schedule the update after its implementation dependencies land. Do not make an owning ticket block on itself. If no update is needed, record why.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), linking the spec and tickets without auto-closing them until the completion check in step 8.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - receives the shared test-policy pointer and development stage, then calls the Skill tool with `tdd` where applicable, at agreed seams within the retained test scope; unstable code keeps only representative happy paths, and a ticket does not receive a separate budget;
   - receives the locations and verification criteria for its documentation deliverables, including any omissions found in step 1. Updates and verifies them in the same worktree; submits ticket-specific docs with the implementation and reports any newly discovered shared doc impact to the orchestrator;
   - merges the integration branch tip into its own branch before reporting done.

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**. Reconcile overlapping tests and support code against the combined project budget; individually small ticket suites can still exceed the shared limit.

6. Recompute the **frontier** from what has landed on the integration branch, not from tracker closure. Start the newly unblocked tickets, including tickets that own shared docs, after their blockers land.

7. Once all tickets have landed, compare the integrated changes against the planned documentation updates and look for additional impact, including when older plans or tickets omit docs. For newly discovered shared updates, reuse the owning ticket if there is one; otherwise assign one owner. Finish all required updates on the integration branch before final review. If a ticket or required update cannot land, report the incomplete result under step 8 instead of starting the final review.

   Call the Skill tool with `code-review` against the integration branch. Include the required documentation updates and their verification criteria in the review brief. Fix the findings in a single fresh **implementer subagent**, and account for any new documentation impact from those fixes.

8. **Verify documentation before closing work.** Confirm every required update is on the integration branch and that its text, examples, or contracts match the final implementation. If required work is missing or cannot be verified, report the outstanding items and affected tickets, leave those tickets open, and keep any PR in draft.

   If the project uses the plan to track execution, record the actual task status, available acceptance results, and approved deviations after verification or when reporting a blocker. Keep this record separate from project docs. Preserve original requirements and decisions; do not archive or delete the plan by default.

   When all required updates are verified and the rest of the spec is complete, finish through the tracker. If there is a draft PR, rewrite its body to describe the final changes and verification, including required documentation. Add applicable closing references, post the code review reports as PR comments, and mark the draft ready. If there is no PR, resolve the tickets according to the tracker workflow. Report the integration branch, documentation updates or no-impact rationale, and any remaining blockers.

9. Clean up all **implementer subagent** worktrees.
