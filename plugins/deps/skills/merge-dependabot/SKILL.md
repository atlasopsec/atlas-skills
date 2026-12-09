---
name: merge-dependabot
description: Review this repository's open Dependabot PRs, merge the green patch and minor updates under the standing permission in the project's README ("Agent merging"), and report what was left for a person. Started only by a person or a scheduled task typing /deps:merge-dependabot; `/deps:merge-dependabot review` reports without merging.
argument-hint: "[review]"
disable-model-invocation: true
---

# Merge Dependabot's updates

This skill merges Dependabot's patch and minor updates when a project has turned agent merging on in its README's "Agent merging" section. That section is the standing permission: it covers Dependabot's patch and minor updates and nothing else. Don't assume branch protection will catch a mistake. Many repos (private ones on GitHub's free plan, for a start) have none, so nothing on GitHub stops a merge with red or missing checks. Every check below is yours to make, and a merge may deploy to production as soon as it lands.

Arguments: `$ARGUMENTS`. If they say `review` (or ask for a dry run), merge nothing: do steps 1 to 3 and report what you would have merged.

Use `gh api` (REST) for everything. `gh pr` and GraphQL are refused in some environments, Claude's cloud sessions among them, and REST works everywhere.

## 0. Find the repository

Take `<owner>/<repo>` from the git remote (`git remote get-url origin`): the last two path segments, without `.git`. In a cloud session the remote can be a local proxy address (`http://…@127.0.0.1:<port>/git/<owner>/<repo>`), and the last two segments are still the repository. Run `git fetch origin` so that `origin/main` is current. If the default branch isn't `main`, read its name from `repos/<owner>/<repo>` (`default_branch`) and use it wherever this file says `main`.

Check that `gh api repos/<owner>/<repo>` answers. If `gh` is missing, isn't signed in, or the remote isn't on GitHub, stop and say so. Don't try another way in. If the answer's `permissions.push` is false, this account can't merge: treat the run as a review. If the field is missing, carry on: GitHub refuses a merge the account can't make, and step 4 stops on that.

## 1. Check that merging is allowed

Read `README.md` and `.claude/settings.json` from `origin/main` (`git show origin/main:<path>`), not from whatever branch is checked out. `main` is what was approved, and a branch that turns agent merging on says it's on before `main` does.

Treat this run as a review, and say why in the report, if:

- the README has no "Agent merging" section, or the section doesn't say agent merging is on;
- `.claude/settings.json` still has a deny rule that blocks merging, such as `Bash(gh pr merge *)` or `mcp__github__merge_pull_request`, or any deny or ask rule that would match the `gh api -X PUT …/merge` call in step 4. Nobody is there to answer an ask in a scheduled run;
- the repository has no workflow in `.github/workflows/` that runs on `pull_request` or `pull_request_target`. Merging on green CI means nothing without CI.

If `.claude/settings.json` doesn't exist on `main`, nothing in the project denies merging: carry on. The README section is still the switch. The session's own permission settings still apply, and a refusal from them stops the run, as step 4 says.

From the README's "Agent merging" section, take the list of files to read release notes against (step 2). It's a short list of paths such as Dockerfiles, build configs, and the code that depends most on a library's behaviour. If the section has no list, find where the code uses each updated package yourself.

## 2. Decide what each PR is

List the open PRs by `dependabot[bot]` (`repos/<owner>/<repo>/pulls?state=open&per_page=100`), and for each one decide:

- **A major update waits for a person.** Majors break things often enough that a person decides when to take one. Say what it would take: which code uses the package, and whether its release notes name anything the project relies on.
- **`@types/node` stays at the major in `.node-version`** (or `.nvmrc`, or `engines.node` in `package.json`, whichever the project uses). Newer types describe APIs the runtime doesn't have, so they wait for the Node version itself to move, in an upgrade PR of its own. If `main` already has the version a PR offers, Dependabot closes the PR itself: just mention it. If the project names no Node version, there's nothing to hold `@types/node` to. Its minor and patch updates are like any other, and a major waits for a person like any other major. Say in the report that pinning the Node version would let this rule apply.

Tell a major from a minor or patch by the version numbers, not by the PR's title or group name. The description has an `Updates <package> from A to B` line for every package in it (and a table for a group). A change in the first number is a major. For a 0.x version, a change in the second number counts as a major too, since semver promises nothing before 1.0. A grouped PR, whatever its group is called, is only as safe as its biggest update: one major in the group makes the whole PR a person's.

- **A patch or minor update can be merged.** First read the release notes and changelog in the PR's description. Someone should read them before a merge, and here that's you. Read them against the files listed in the README section, and for anything that could affect the project, find where the code uses it and decide whether it still works. Things worth looking for:
  - a changed error type or message, where the code checks errors by type or text;
  - a removed or renamed option, API, or default;
  - a build, bundler, runtime, or config change, read against the project's Dockerfiles and build config;
  - a security fix, which is a reason to merge sooner.

  If a note needs a person's judgment, leave the PR and say which note and why.

## 3. Check the PR again right before merging it

Read the PR fresh (`repos/<owner>/<repo>/pulls/N`), since Dependabot may have pushed a new commit since step 2, and check all of this on its latest head SHA.

**The checks that should have run did, and passed.** Read every check run on the commit from `repos/<owner>/<repo>/commits/<sha>/check-runs?per_page=100`. Don't use the combined `commits/<sha>/status` endpoint: GitHub Actions reports through check runs, not statuses, and in Claude's cloud sessions the combined status always reads `pending` with 0 statuses, so it tells you nothing.

Work out which checks the PR needs from the workflows themselves, not from memory or a table:

1. List the PR's changed files (`pulls/N/files?per_page=100`).
2. Read each `.github/workflows/*.yml` at the PR's head SHA (`git fetch origin pull/N/head` and `git show <sha>:<path>`, or `repos/<owner>/<repo>/contents/<path>?ref=<sha>`). Head, because Dependabot can change a workflow file itself, for example an action's pin.
3. A workflow must run for this PR if it triggers on `pull_request` (or `pull_request_target`) and its filters let this PR through:
   - no `paths` and no `paths-ignore`: it always runs;
   - `paths`: it runs if any changed file matches a pattern. In these globs `*` doesn't cross `/`, `**` does, and a later `!pattern` excludes what an earlier one included;
   - `paths-ignore`: it runs unless every changed file matches an ignore pattern;
   - `branches` / `branches-ignore` must allow the base branch.
   A workflow that only triggers on `push`, `schedule`, or `workflow_dispatch` doesn't run on PRs: ignore it.
4. Each job in a workflow that must run should have a check run on the commit. A job's check run is named after its `name:`, or its job id when it has none. A job that calls a reusable workflow (`uses: …/.github/workflows/x.yml@…`) reports as `<job> / <called job>`, and a matrix job as `<job> (<values>)`. So match on the exact name or on that prefix.

An example of the logic, from the project this skill came from: a secrets scan with no `paths` must run on every PR. A Go workflow filtered to `api/**` runs when the PR changes the Go modules. A web workflow filtered to the web app's paths, `package.json`, and the lockfile runs for npm updates. An end-to-end workflow filtered to both runs for either. A Go module update there therefore needs the scan, Go, and end-to-end checks, and nothing from the web workflow.

Then:
- **At least one check ran.** If no workflow would run for this PR, or its latest commit has no check runs at all, leave the PR: with nothing to be green, there's nothing to merge on.
- Every check run on the commit must be `completed` with conclusion `success`. One still running means wait, and come back to it later in the run. One that failed, timed out, was cancelled, or is missing means leave the PR.
- A check that never ran doesn't count as passing. Anything that lets a person merge without CI, such as running out of Actions minutes, is for people, not agents.
- A `skipped` check run is fine only when the skip is by design for Dependabot's PRs. That covers a job whose `if:` leaves out `dependabot[bot]` or bots in general, or a shared workflow that skips bots by design, as PR-title checks often do. Such a workflow still triggers on the PR, so it reports, but a skip is its expected result. Any other skip, such as a draft condition, an earlier job failing, or an `if:` you can't explain, means leave the PR and say so.

**`mergeable_state` is `clean`.** `unstable` means a check isn't green yet (still running, or failed): treat it as the checks above say. `unknown` means GitHub is still working it out: read the PR again shortly. `blocked` means something on GitHub (a rule or required review) stops it: leave the PR. `dirty` means a conflict, which is step 5.

**No person has reviewed or commented on it.** If `pulls/N/reviews`, `pulls/N/comments`, or `issues/N/comments` has anything from someone other than `dependabot[bot]`, leave the PR for a person. Someone who looked at it may know something the checks don't. Your own earlier comments from a previous run of this skill don't count. Recognise them by the Claude Code footer in step 4.

## 4. Merge one PR at a time

Merge one at a time, so that if a deploy breaks, it points at one PR.

1. Add the agent merge footer as the last lines of the PR's description (`gh api -X PATCH repos/<owner>/<repo>/pulls/N -f body=<whole body with footer>`). Anyone reading the PR later should see that an agent merged it and under what permission:

   ```
   ---
   Merged by an agent on green CI (standing permission: README, "Agent merging").
   ```

2. Squash-merge, pinned to the SHA you checked, so that a commit pushed in the meantime can't be merged unchecked:
   `gh api -X PUT repos/<owner>/<repo>/pulls/N/merge -f merge_method=squash -f sha=<head sha>`
3. Comment on the PR (`gh api repos/<owner>/<repo>/issues/N/comments -f body=…`). Write one line on what you read in the release notes, and that it was merged on green CI (and is deploying, if merges deploy). Then a blank line, `---`, and `_Generated by [Claude Code](https://claude.ai/code)_`.

If the merge is refused, by GitHub or by a permission check in this session, take the footer back out of the description and stop merging. A refusal is a decision about this run, not an obstacle. Report it, and never look for another way to merge: no other endpoint, tool, or command, no admin override, no changing settings.

## 5. PRs that conflict after a merge

PRs that change the same lockfile (`package-lock.json`, `pnpm-lock.yaml`, `go.sum`, and the like) conflict once one of them merges. Dependabot rebases them itself, usually within the hour. Leave its branches and PRs to it: don't push to them, close them, reopen them, or comment `@dependabot rebase`.

If any are still waiting for a rebase or for CI, and this session can schedule a message to itself (for example `send_later`), come back in 30 minutes and do steps 3 and 4 for them again, at most 4 times. Otherwise leave them for next week and say so.

## What this skill never touches

- `main` directly: no pushes, no commits;
- hosting or production;
- CI and repository settings;
- `.claude/settings.json`;
- any PR that isn't a Dependabot patch or minor update.

All of those need a person.

## Report

End with a short report:

- what was merged, with the notable version changes and anything in the notes worth knowing;
- what was left and why (majors, red or missing checks, a note needing a person, a review or comment from someone);
- anything still waiting on Dependabot's rebase;
- if a merge changed a Dockerfile, a base image, or the runtime version, a reminder to check the deploy.

When a scheduled task started this run (its message says it was fired by a schedule or routine), nobody is watching the session. If this session can send a push notification (`PushNotification`), also send the report as one: a few lines, merged and left. A task that wakes an existing session can't notify anyone on its own, so the notification has to come from here. A run started by a person needs none.

When a run teaches something (a check to add, a note that misled you), say so in the report, so the skill can be improved.
