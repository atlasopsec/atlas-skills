---
name: setup-agent-merging
description: Set this repository up for agent merging of Dependabot's patch and minor updates, once. Opens a PR that adds the README's "Agent merging" section (the policy, and the files to read release notes against), removes the merge deny rules from .claude/settings.json, and enables the deps plugin, then explains how to schedule /deps:merge-dependabot weekly. Started only by a person typing /deps:setup-agent-merging.
disable-model-invocation: true
---

# Set up agent merging

This sets one repository up for `/deps:merge-dependabot`, which merges Dependabot's green patch and minor updates. That skill merges by default unless the README says Off or a deny rule blocks it, so in most projects the deny rules are what stop it today. Removing them and writing the policy down is a policy change. Everything this skill changes goes in one PR for the repository's owner to read and merge. Merging that PR is the approval, so never merge it yourself.

## 0. Check the repository first

- Take `<owner>/<repo>` from `git remote get-url origin` (the last two path segments, without `.git`), and the default branch from `repos/<owner>/<repo>` (`default_branch`). This file calls it `main`.
- `git fetch origin`. If the README on `origin/main` already has an "Agent merging" section, show it and ask what the person wants changed instead of adding a second one.
- Look at `.github/dependabot.yml`. If there isn't one, say that Dependabot version updates aren't configured, so there will be nothing to merge, and ask whether to carry on.
- Look at `.github/workflows/*.yml` for workflows that run on `pull_request`. Agent merging means merging on green CI. If no checks run on PRs, there is nothing to be green, so stop and say so. If some kinds of change get no check at all (for example, no workflow covers the lockfile), point that out: those PRs would merge on the other checks alone.

## 1. Agree the list of files to read release notes against

`merge-dependabot` reads each update's release notes against a short list of files in the README section. The list should name the files where a dependency change is most likely to break something unnoticed. Propose one from what's in the repo, usually 3 to 8 paths:

- Dockerfiles and base images;
- build and framework config (`next.config.*`, `vite.config.*`, `tsconfig.json`, `go.mod`'s toolchain line, and the like);
- the code that wraps the most important libraries, especially where it checks error types or messages, or relies on a default.

Show the list, with a few words on why each is there, and ask the person to confirm or change it (with `AskUserQuestion` if you have it). Don't go on until they have.

## 2. Make the changes on a branch

Create a branch from `origin/main` (for example `agent-merging`) and make these three changes. Change nothing else.

### a. The README section

Add this section to `README.md`. If there's no `README.md`, create one in the same PR: the repository's name as a heading, then this section. Say so in the PR description. A README with another name (`readme.md`, `README.rst`) doesn't count, since merge-dependabot reads `README.md`: ask whether to rename it or add `README.md` beside it.

Put it where the README talks about contributing, dependencies, or CI if it has such a place, otherwise at the end. Match the README's heading level. Fill in the file list from step 1, and leave the rest as written: `merge-dependabot` reads this section for the word **Off** and for the list.

````markdown
## Agent merging

**On**, approved in the PR that added this section. An agent may merge Dependabot's patch and minor updates under this standing permission, and nothing else. A major update, or any other PR, waits for a person.

It merges only when every check that should run on the PR's latest commit ran and passed, there's no conflict, and no person has reviewed or commented on it. It reads each update's release notes first, squash-merges one PR at a time, ends the description with the agent merge footer, and comments on the PR:

```
---
Merged by an agent on green CI (/deps:merge-dependabot).
```

Release notes are read against:

- `path/one`: why it matters
- `path/two`: why it matters

The steps are the `merge-dependabot` skill's, from the `deps` plugin (https://github.com/atlasopsec/atlas-skills), enabled in `.claude/settings.json`. Run it with `/deps:merge-dependabot`, or `/deps:merge-dependabot review` to merge nothing. Claude never starts it on its own. To turn agent merging off, change **On** to **Off**. Deleting this section doesn't turn it off: `merge-dependabot` merges by default.
````

### b. Remove the merge deny rules

In `.claude/settings.json`, remove only the deny rules that block merging a PR: `Bash(gh pr merge *)` and `mcp__github__merge_pull_request`, and close variants of them (`Bash(gh pr merge:*)`, `Bash(gh pr merge)`). Keep every other rule, in its order, and keep the file's formatting. If the file has neither rule, say so and change nothing here.

If an ask rule also covers merging, mention it. A scheduled run has nobody to answer the question, so it will merge nothing. Don't remove it unless the person says to.

### c. Enable the plugin for the project

In the same file, add the marketplace and enable the plugin, merging with any existing `extraKnownMarketplaces` and `enabledPlugins` keys rather than replacing them:

```json
"extraKnownMarketplaces": {
  "atlas-skills": {
    "source": { "source": "github", "repo": "atlasopsec/atlas-skills" }
  }
},
"enabledPlugins": {
  "deps@atlas-skills": true
}
```

If `.claude/settings.json` doesn't exist, create it with just these keys. Check that the file is still valid JSON before committing.

## 3. Open the PR

Commit, push the branch, and open a PR (`gh api repos/<owner>/<repo>/pulls -f head=<branch> -f base=main -f title=… -f body=…`). Give it a title in the repository's usual style, such as `chore: turn on agent merging for Dependabot updates`. In the description:

- what the PR allows and what it doesn't: Dependabot patch and minor updates only, on green CI;
- that merging the PR is the approval;
- the deny rules removed and the plugin enabled;
- that each clone needs `claude plugin install deps@atlas-skills --scope project` once (or `/plugin install` and pick project scope). Enabling a plugin in the project's settings doesn't install it.

Don't merge it. Say it's waiting for them.

## 4. Explain the weekly schedule

Only the person can create the schedule. It lives in their Claude account, not in the repo. Dependabot opens its weekly PRs on the day `dependabot.yml` says (Monday by default), so suggest running the day after. Tell them what's known, and be clear about what isn't tested yet:

**What worked, with a project-level copy of the skill:**
- A scheduled task that starts a fresh cloud session each time got no repository cloned. It saw neither the project nor its skills. Listing the repository on the task's environment didn't help.
- What worked: first create a cloud session with the repository attached (the Claude Code remote tools' `create_session` with `source_url`, in a personal environment with no extra network hosts). Then create a weekly task that wakes that session (`create_trigger` with `persistent_session_id`), whose prompt is the skill's slash command. A scheduled slash command runs the skill even though `disable-model-invocation` stops Claude from starting it on its own. Each week's run lands in that one session, so it must not be deleted.

**Not tested yet:**
- Whether that cloud session loads this plugin from the project's settings. Claude Code's docs say a cloud session doesn't add the marketplaces a repository lists under `extraKnownMarketplaces`, because that needs the workspace trust dialog. Plugins for cloud sessions come from the person's claude.ai account (claude.ai/customize/plugins). So the likely path is to add this marketplace and plugin there too. Either way, fire the task once by hand and check that `/deps:merge-dependabot` loads before relying on it.
- Creating the task on claude.ai with the repository selected, instead of with the remote tools.
- A local scheduled task in the Claude desktop app. It uses local settings, so the plugin loads, but it only runs while the computer is on and awake.

Until the PR is merged, any merge deny rules on `main` keep a scheduled run to a review. If `main` has no deny rules, a scheduled run merges even before then. For a safe first test, set the schedule's prompt to `/deps:merge-dependabot review`, and change it once the PR is merged.
