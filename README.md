# atlas-skills

Claude Code skills, packaged as a [plugin marketplace](https://code.claude.com/docs/en/plugins). Each plugin lives in `plugins/<name>/` and is listed in `.claude-plugin/marketplace.json`.

## Plugins

### `deps`: dependency and merge workflows

| Skill | What it does |
|---|---|
| `/deps:merge-dependabot` | Reviews the repository's open Dependabot PRs and merges the green patch and minor updates, one at a time. It merges by default: a project turns it off with an "Agent merging" section in its README that says **Off**, or a deny rule in `.claude/settings.json`. It reports what it left for a person: majors, red or missing checks, release notes that need a judgment, and PRs someone has commented on. `/deps:merge-dependabot review` reports without merging. |
| `/deps:setup-agent-merging` | Run once in a project. It opens a PR that adds the README's "Agent merging" section (the policy, and the files to read release notes against; it creates the README if there isn't one), removes the merge deny rules from `.claude/settings.json`, and enables this plugin there. Then it explains how to schedule the weekly run. |

Both are started only by a person or a scheduled task typing the command (`disable-model-invocation: true`). Claude never starts them on its own.

What `merge-dependabot` checks before every merge:

- The project hasn't turned it off: the README on `main` doesn't say Off, no deny rule in `.claude/settings.json` on `main` blocks merging, the repo has CI on pull requests, and the account can push.
- The update is a patch or minor. For a 0.x version, a change in the second number counts as a major. A grouped PR is only as safe as its biggest update. `@types/node` never moves past the major in `.node-version`.
- The release notes say nothing that affects the project, read against the files the README lists.
- Every check that should run did, and passed, on the PR's latest commit. Which checks should run is worked out from the `paths:` filters in `.github/workflows/*.yml`. It reads check runs, never the combined status endpoint.
- `mergeable_state` is `clean`, and no person has reviewed or commented on the PR.

It squash-merges pinned to the checked SHA, adds an agent merge footer to the description, and comments on the PR. If a merge is refused, it stops: it never looks for another way to merge. It never touches `main` directly, hosting, CI or repository settings, `.claude/settings.json`, or any PR that isn't a Dependabot patch or minor update.

The skill was first written and tested in one of atlasopsec's own projects, then made general here.

## Install

### For yourself

In Claude Code:

```
/plugin marketplace add atlasopsec/atlas-skills
/plugin install deps@atlas-skills
```

Or from a terminal:

```
claude plugin marketplace add atlasopsec/atlas-skills
claude plugin install deps@atlas-skills
```

### For a whole project

Add this to the project's `.claude/settings.json` and commit it:

```json
{
  "extraKnownMarketplaces": {
    "atlas-skills": {
      "source": { "source": "github", "repo": "atlasopsec/atlas-skills" }
    }
  },
  "enabledPlugins": {
    "deps@atlas-skills": true
  }
}
```

`/deps:setup-agent-merging` adds these lines for you. Two things the settings alone don't do:

- Claude Code only reads a repository's marketplaces after you accept the workspace trust dialog for that folder.
- Enabling a plugin in project settings doesn't install it. Each clone runs this once: `claude plugin install deps@atlas-skills --scope project` (or `/plugin install`, choosing project scope).

Claude Code on the web and other cloud sessions don't add the marketplaces a repository lists. For those, add the marketplace and plugin to your claude.ai account (claude.ai/customize/plugins).

## Updates

The plugins carry no version number, so every commit to this repository is a new version. Update with `/plugin marketplace update atlas-skills`, or `claude plugin update deps@atlas-skills`.

## Layout

```
.claude-plugin/marketplace.json      the marketplace: its name and plugin list
plugins/deps/.claude-plugin/plugin.json
plugins/deps/skills/merge-dependabot/SKILL.md
plugins/deps/skills/setup-agent-merging/SKILL.md
```

Check changes with `claude plugin validate .` before committing.

## Licence

[MIT](LICENSE)
