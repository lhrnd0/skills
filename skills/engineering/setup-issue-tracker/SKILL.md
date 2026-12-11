---
name: setup-issue-tracker
description: "Set up, switch, or repair a repo's issue tracker in shared or local mode. Supports Backlog.md, GitHub, GitLab, and Markdown."
---

# Setup Issue Tracker

Configure one tracker for the repo. When called by `setup-project`, use the supplied repo root and mode. Return the tracker target and planned edits and commands for the combined draft. Apply them only after the user approves that draft.

## 1. Inspect and choose

When run directly, resolve the Git repo root. If it fails, report that setup requires a Git repo. Record the starting Git status. Read the remotes and the tracker sections in `AGENTS.md` and `AGENTS.local.md`. Inspect existing tracker files and follow any older tracker pointers. Report the evidence before asking what to change.

When run directly, confirm the mode. In shared mode, save `docs/agents/issue-tracker.md` and reference it from `AGENTS.md`. In local mode, save `.docs/agents/issue-tracker.md` and reference it from `AGENTS.local.md`. Recommend a clear existing mode. Otherwise recommend shared when the user owns the repo or the team agrees to commit the guidance. Recommend local when permission is unclear. If either local path is already tracked, resolve that conflict before writing in local mode.

Keep the existing tracker when it fits. If several trackers exist, ask which one should receive new issues. If none fit, suggest the host's tracker or Backlog.md for a repo without a matching host. Confirm the exact target and consult its procedure:

- [Backlog.md](backlog.md)
- [GitHub Issues](github.md)
- [GitLab Issues](gitlab.md)
- [Markdown](markdown.md)

Use the procedure's **Explore** and **Ask** sections. Confirm the hosted repo or project, or the local task path. Shared and local mode control local files. Hosted issues keep the visibility of their tracker.

## 2. Draft and apply

Draft `issue-tracker.md` from the chosen template. Resolve relative links from the document's directory. Omit template metadata and seed comments. Draft a one-line **Issue tracker** summary that refers to the document by its repo-relative path. Include the required tracker commands and scope hosted commands to the confirmed target.

When run directly, include any required discovery changes in the draft. For shared mode, use `AGENTS.md` and preserve its other instructions. For local mode, use the Git common directory's `info/exclude` for `/AGENTS.local.md`, `/.docs/agents/`, and the tracker's local paths. The global instructions should find the tracker reference in `AGENTS.local.md` and fall back to `AGENTS.md`.

When repairing or switching modes, move only the approved tracker instructions into `issue-tracker.md`. Replace old tracker pointers with the new one. If older guidance routes or labels issues by author, replace those rules with one workflow for the confirmed tracker. If triage guidance was nested in the old tracker section, preserve it as a separate section. Preserve issues and their labels unless the user approves a migration.

When run directly, show the draft and ask for approval. After approval, write the tracker document and reference and apply the approved discovery changes. Preserve unrelated sections and existing triage mappings. Apply the tracker procedure's **Commands** section. Add any missing approved local exclude entries.

## 3. Verify

Check that the reference points to the tracker document for the chosen mode. Verify that the document names the confirmed tracker and that its links resolve. In local mode, verify that agents can find `AGENTS.local.md` through their global instructions. Check that local setup paths are ignored and untracked. Compare the final Git status with the baseline and approved changes.

Run the backend procedure's **Verify** checks. Report the tracker, guidance location, and any incomplete checks.
