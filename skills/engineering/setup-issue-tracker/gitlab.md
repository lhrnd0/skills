# Tracker procedure: GitLab

Read during `/setup-issue-tracker` when the tracker is `gitlab`. The mode is already chosen.

In both modes the issues live on GitLab, visible to everyone with access to the project. The mode only decides where this repo's tracker docs live.

## Explore

- `glab auth status`. `glab` missing → stop and tell the user; install it only after they agree (`brew install glab`). Not logged in → ask the user to run `! glab auth login`.
- Confirm the GitLab project URL. Use a matching remote as a suggestion when present.
- Use `glab repo view <project-url> --output json` to confirm the project resolves and issues are enabled.

## Ask

Nothing beyond the shared sections.

## Commands

None.

## Template

`templates/issue-tracker-gitlab.md`. Leave the "MRs as a request surface" flag at **no** and do not raise it.

Identify the GitLab project URL in `issue-tracker.md`. Use `--repo <project-url>` for issue and label commands. Resolve project IDs explicitly in `glab api` examples.

## Exclude lines (local)

None.

## Labels

List the existing labels with `glab label list --repo <project-url>`. Check for `created-by-human` and `created-by-agent`. Create each missing approved origin label with `glab label create --name "<label>" --repo <project-url>`. If permission is missing, report the absent labels.

## Verify

- `glab issue list --repo <project-url> --per-page 1` succeeds.
- Both origin labels appear in `glab label list --repo <project-url>`.
