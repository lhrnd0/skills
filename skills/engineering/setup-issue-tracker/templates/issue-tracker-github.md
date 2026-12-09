<!-- seed: mattpocock/skills setup-matt-pocock-skills v1.3.1/issue-tracker-github.md. Drop this line when writing. -->

# Issue tracker: GitHub

<!-- human -->

## Human tracker: GitHub

Requests for this repo live as GitHub issues. Use the `gh` CLI for all operations. Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

Categories map to <!-- issue-types -->issue types<!-- /issue-types --><!-- labels -->labels<!-- /labels -->:

| Category  | On GitHub |
| --------- | --------- |
| `epic`    | `<mapped>` |
| `feature` | `<mapped>` |
| `task`    | `<mapped>` |
| `bug`     | `<mapped>` |
| `chore`   | `<mapped>` |

- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <number> --body "..."`. Use a heredoc for multi-line bodies.
- **Create a sub-issue**, only when a human asks: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>`. <!-- no-sub-issues -->Put `Part of #<parent>` at the top of the child body.<!-- /no-sub-issues -->
- **Read blockers**: `gh api repos/<owner>/<repo>/issues/<n>/dependencies/blocked_by`. <!-- no-dependencies -->Read the `Blocked by: #<n>` line at the top of the body.<!-- /no-dependencies -->
- **Milestones**: `gh issue edit <number> --milestone <name>`, with a name from `gh api repos/<owner>/<repo>/milestones --jq '.[].title'`.

Humans create, label, and close issues. Agents read issues and comment on them.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number> --comments` and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create an item in the agent tracker. Create a GitHub issue only when a human asks for one.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above, or read the item in the agent tracker.

<!-- /human -->
