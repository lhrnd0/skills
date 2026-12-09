# Tracker procedure: GitLab

GitLab can be only the human tracker. Agents read its issues and comment on them. Agent items live in the agent tracker.

In both modes the issues live on GitLab, visible to everyone with access to the project. The mode only decides where the guidance lives.

## Native features

| Concept      | Native feature                                                   | Check                                                      |
| ------------ | ---------------------------------------------------------------- | ---------------------------------------------------------- |
| Category     | Labels such as `bug`, `feature`; epics for `epic` (paid tiers)   | `glab label list`; `glab api groups/<group>/epics`         |
| Parent-child | Epics hold issues; child tasks under an issue                    | The epics check; one `glab api` read of an issue's links   |
| `blocks`     | `/blocked_by #<n>` quick action (paid tiers)                     | `glab api projects/:id/issues/<iid>/links` on one issue    |
| Milestone    | `glab issue update <n> --milestone <name>`                       | `glab api projects/:id/milestones`                         |
| Labels       | `glab issue update --label` / `--unlabel`                        | `glab label list`                                          |

Gap conventions, only for features the checks show missing:

- **Category**: a label for each category. `epic` is a label on the free tier.
- **Parent-child**: `Part of #<parent>` as the first line of the child description.
- **`blocks`**: `Blocked by: #<n>, #<n>` as the first line of the description.
- **`discovered-from`**: no native feature. Agents create discovered work as items, not as issues.

## Explore

- `glab auth status`. `glab` missing → stop and tell the user; install it only after they agree (`brew install glab`). Not logged in → ask the user to run `! glab auth login`.
- The GitLab remote (`gitlab.com` or a self-hosted host). No GitLab remote → help the user add one before going on.
- `glab repo view` to confirm the project resolves and issues are enabled.
- Run each **Check** in the table. Record which native features work.
- Read the existing labels. Map each category and triage role to one that exists.

## Ask

Show the category map and the triage label map. Ask before creating any missing label.

## Commands

None.

## Template

`templates/issue-tracker-gitlab.md`. Keep only the native features that work. Leave the "MRs as a request surface" flag at **no** and do not raise it.

## Exclude lines (local)

None.

## Labels

Create only the missing labels the user approved: `glab label list`, then `glab label create --name "<label>"`. Without permission, tell the user which labels are missing.

## Verify

- `glab issue list --per-page 1` succeeds.
- Every mapped label appears in `glab label list`.
- The guide names only native features that passed their check.
