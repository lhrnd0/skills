<!-- seed: mattpocock/skills setup-matt-pocock-skills v1.3.1/issue-tracker-gitlab.md. Drop this line when writing. -->

# Issue tracker: GitLab

Issues and specs live in GitLab Issues for `<project-url>`. Use `glab` with `--repo <project-url>` for issue and MR commands.

- **Create an issue**: `glab issue create --title "<title>" --description "<description>"`.
- **Read an issue**: `glab issue view <number> --comments`. Use `-F json` for machine-readable output.
- **List issues**: `glab issue list -O json` with appropriate `--label` filters.
- **Comment on an issue**: `glab issue note <number> --message "..."`. GitLab calls comments "notes".
- **Read blockers**: use `glab api projects/:id/issues/<iid>/links`. If blocking links are unavailable, read the `Blocked by: #<n>` line at the top of the description.
- **Read the parent**: use `glab issue view <number> -F json` to find the epic. If epics are unavailable, read the `Part of #<parent>` line at the top of the description.
- **Milestones**: `glab issue update <number> --milestone <name>`, with a name from `glab api projects/:id/milestones`.
- **Merge requests**: GitLab calls PRs "merge requests". Use `glab mr view`, `glab mr note`, etc., the same shape as `gh pr ...` with `mr` in place of `pr` and `note`/`--message` in place of `comment`/`--body`.
- **Apply or remove labels**: use `glab issue update <number> --label "<label>"` or `--unlabel "<label>"`.
- **Close an issue**: post the reason with `glab issue note`, then run `glab issue close <number>`.

## Merge requests as a triage surface

**MRs as a request surface: no.** _(Set to `yes` if this repo treats external merge requests as feature requests; `/triage` reads this flag.)_

When set to `yes`, MRs run through the same labels and states as issues, using the `glab mr` equivalents:

- **Read an MR**: `glab mr view <number> --comments` and `glab mr diff <number>` for the diff.
- **List external MRs for triage**: `glab mr list -F json`, then keep only MRs whose author is not a project member/owner (a contributor's MR, not a maintainer's in-flight work).

Unlike GitHub, GitLab numbers issues and MRs separately, so `#42` is unambiguous once you know which surface the maintainer means.

## When a skill says "publish to the issue tracker"

Create a GitLab issue in the configured project.

## When a skill says "fetch the relevant ticket"

Read the issue in the configured project.
