# Tracker procedure: GitHub

Read during `/setup-issue-tracker` when the tracker is `github`. The mode is already chosen.

In both modes the issues live on GitHub, visible to everyone with access to the repo. The mode only decides where this repo's tracker docs live.

## Explore

- `gh auth status`. Not logged in → ask the user to run `! gh auth login`.
- Confirm the GitHub destination as `[HOST/]OWNER/REPO`. Use a matching remote as a suggestion when present.
- `gh repo view <target> --json hasIssuesEnabled,viewerPermission`. Issues disabled → tell the user; enabling them is their call.

## Ask

Nothing beyond the shared sections.

## Commands

None.

## Template

`templates/issue-tracker-github.md`. Leave the "PRs as a request surface" flag at **no** and do not raise it.

Identify the GitHub repo in `issue-tracker.md`. Use `--repo <target>` for issue and label commands. Use the confirmed repo path and host in `gh api` examples.

## Exclude lines (local)

None.

## Labels

List the existing labels with `gh label list --repo <target> --json name`. Check for `created-by-human` and `created-by-agent`. Create each missing approved origin label with `gh label create "<label>" --repo <target>`. If permission is missing, report the absent labels.

## Verify

- `gh issue list --repo <target> --limit 1` succeeds.
- Both origin labels appear in `gh label list --repo <target>`.
