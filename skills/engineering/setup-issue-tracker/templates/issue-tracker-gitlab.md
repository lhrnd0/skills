<!-- seed: mattpocock/skills setup-matt-pocock-skills v1.3.1/issue-tracker-gitlab.md. Drop this line when writing. -->

# Issue tracker: GitLab

<!-- human -->

## Human tracker: GitLab

Requests for this repo live as GitLab issues. Use the [`glab`](https://gitlab.com/gitlab-org/cli) CLI for all operations. Infer the repo from `git remote -v`; `glab` does this automatically when run inside a clone.

Categories map to labels<!-- epics -->, and `epic` maps to GitLab epics<!-- /epics -->:

| Category  | On GitLab  |
| --------- | ---------- |
| `epic`    | `<mapped>` |
| `feature` | `<mapped>` |
| `task`    | `<mapped>` |
| `bug`     | `<mapped>` |
| `chore`   | `<mapped>` |

- **Read an issue**: `glab issue view <number> --comments`. Use `-F json` for machine-readable output.
- **List issues**: `glab issue list -O json` with appropriate `--label` filters.
- **Comment on an issue**: `glab issue note <number> --message "..."`. GitLab calls comments "notes".
- **Read blockers**: `glab api projects/:id/issues/<iid>/links`. <!-- no-blocking-links -->Read the `Blocked by: #<n>` line at the top of the description.<!-- /no-blocking-links -->
- **Read the parent**: <!-- epics -->the issue's epic in `glab issue view <number> -F json`.<!-- /epics --><!-- no-epics -->the `Part of #<parent>` line at the top of the description.<!-- /no-epics -->
- **Milestones**: `glab issue update <number> --milestone <name>`, with a name from `glab api projects/:id/milestones`.
- **Merge requests**: GitLab calls PRs "merge requests". Use `glab mr view`, `glab mr note`, etc., the same shape as `gh pr ...` with `mr` in place of `pr` and `note`/`--message` in place of `comment`/`--body`.

Humans create, label, and close issues. Agents read issues and comment on them.

## Merge requests as a triage surface

**MRs as a request surface: no.** _(Set to `yes` if this repo treats external merge requests as feature requests; `/triage` reads this flag.)_

When set to `yes`, MRs run through the same labels and states as issues, using the `glab mr` equivalents:

- **Read an MR**: `glab mr view <number> --comments` and `glab mr diff <number>` for the diff.
- **List external MRs for triage**: `glab mr list -F json`, then keep only MRs whose author is not a project member/owner (a contributor's MR, not a maintainer's in-flight work).

Unlike GitHub, GitLab numbers issues and MRs separately, so `#42` is unambiguous once you know which surface the maintainer means.

## When a skill says "publish to the issue tracker"

Create an item in the agent tracker. Create a GitLab issue only when a human asks for one.

## When a skill says "fetch the relevant ticket"

Run `glab issue view <number> --comments`, or read the item in the agent tracker.

<!-- /human -->
