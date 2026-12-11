<!-- seed: mattpocock/skills setup-matt-pocock-skills v1.3.1/issue-tracker-github.md. Drop this line when writing. -->

# Issue tracker: GitHub

Issues and specs live in GitHub Issues for `<target>`. Use `gh` with `--repo <target>` for issue and PR commands.

- **Create an issue**: `gh issue create --title "<title>" --body-file <file>`.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <number> --body "..."`. Use a heredoc for multi-line bodies.
- **Create a sub-issue**: use `gh issue create --parent <parent> ...` or `gh issue edit <parent> --add-sub-issue <child>`. If sub-issues are unavailable, put `Part of #<parent>` at the top of the child body.
- **Read blockers**: use `gh api repos/<owner>/<repo>/issues/<n>/dependencies/blocked_by`. If dependencies are unavailable, read the `Blocked by: #<n>` line at the top of the body.
- **Milestones**: `gh issue edit <number> --milestone <name>`, with a name from `gh api repos/<owner>/<repo>/milestones --jq '.[].title'`.
- **Apply or remove labels**: use `gh issue edit <number> --add-label "<label>"` or `--remove-label "<label>"`.
- **Close an issue**: `gh issue close <number> --comment "<reason>"`.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number> --comments` and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue in the configured repo.

## When a skill says "fetch the relevant ticket"

Read the issue in the configured repo.
