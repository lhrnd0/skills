# Tracker procedure: markdown

Read during `/setup-issue-tracker` when the tracker is `markdown`. The mode is already chosen.

Issues live as files under `.scratch/<feature-slug>/`. Good for solo work, quick projects, and repos without a remote.

## Explore

- `.scratch/` exists? Then it is already in use; keep its files.
- `git check-ignore .scratch` and `git ls-files .scratch` to see whether it is ignored or tracked now.

## Ask

Nothing beyond the shared sections.

## Commands

`mkdir -p .scratch`.

- **shared**: `.scratch/` is committed. If a `.gitignore` rule ignores it, tell the user and remove the rule only with their agreement.
- **local**: `.scratch/` stays out of git (exclude line below). If files under it are already tracked, tell the user; untracking them (`git rm -r --cached .scratch`) is their call.

## Template

`templates/issue-tracker-markdown.md`.

Identify Markdown as the tracker in `issue-tracker.md`.

## Exclude lines (local)

`.scratch/`.

## Labels

Document the issue origin label on a `Labels:` line near the top of each new issue file. Triage state stays on its own `Status:` line. Markdown labels need no registry.

## Verify

- `.scratch/` exists.
- **local**: `git check-ignore .scratch` prints it, and `git ls-files -- .scratch` prints nothing.
- **shared**: `git check-ignore .scratch` prints nothing.
