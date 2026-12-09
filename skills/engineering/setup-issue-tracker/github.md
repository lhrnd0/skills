# Tracker procedure: GitHub

GitHub can be only the human tracker. Agents read its issues and comment on them. Agent items live in the agent tracker.

In both modes the issues live on GitHub, visible to everyone with access to the repo. The mode only decides where the guidance lives.

## Native features

| Concept           | Native feature                                                        | Check                                                         |
| ----------------- | --------------------------------------------------------------------- | ------------------------------------------------------------- |
| Category          | Issue types (organisation repos) or labels such as `bug`, `enhancement` | `gh api orgs/<owner>/issue-types`; `gh label list`          |
| Parent-child      | Sub-issues: `gh issue create --parent`, `gh issue edit --add-sub-issue` | `gh --version` (2.94+), or the `sub_issues` API             |
| `blocks`          | Issue dependencies: `repos/<owner>/<repo>/issues/<n>/dependencies/blocked_by` | A `gh api` read of that endpoint on one issue          |
| Milestone         | `gh issue edit <n> --milestone <name>`                                | `gh api repos/<owner>/<repo>/milestones`                      |
| Labels            | `gh issue edit --add-label` / `--remove-label`                        | `gh label list`                                               |

Gap conventions, only for features the checks show missing:

- **Category**: a label for each category.
- **Parent-child**: `Part of #<parent>` as the first line of the child body.
- **`blocks`**: `Blocked by: #<n>, #<n>` as the first line of the body.
- **`discovered-from`**: no native feature. Agents create discovered work as items, not as issues.

## Explore

- `gh auth status`. Not logged in → ask the user to run `! gh auth login`.
- The GitHub remote and its `owner/repo`. No GitHub remote → help the user add one before going on; the tracker cannot work without it.
- `gh repo view <owner/repo> --json hasIssuesEnabled,viewerPermission`. Issues disabled → tell the user; enabling them is their call.
- Run each **Check** in the table. Record which native features work.
- Read the existing labels and issue types. Map each category and triage role to one that exists, such as `enhancement` → `feature`.

## Ask

Show the category map and the triage label map. Ask before creating any missing label.

## Commands

None.

## Template

`templates/issue-tracker-github.md`. Keep only the native features that work. Leave the "PRs as a request surface" flag at **no** and do not raise it.

## Exclude lines (local)

None.

## Labels

Create only the missing labels the user approved: `gh label list --json name`, then `gh label create "<label>"`. Creating labels needs triage permission or higher; without it, tell the user which labels are missing.

## Verify

- `gh issue list --repo <owner/repo> --limit 1` succeeds.
- Every mapped label appears in `gh label list`.
- The guide names only native features that passed their check.
