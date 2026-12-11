---
name: setup-project
description: "Configure a repo's issue tracker, triage labels, and domain docs for agent work in shared or local mode."
---

# Setup Project

Set up the project guidance the engineering skills use:

- **Issue tracker** tells agents where to file and find issues.
- **Triage labels** map the five triage roles to the tracker's labels.
- **Domain docs** tell agents which glossaries and ADRs to read.

## Process

### 1. Explore

Resolve the Git repo root with `git rev-parse --show-toplevel`. If that fails, report that setup requires a Git repo. Then inspect:

- The remotes and existing tracker instructions.
- `AGENTS.md`, `AGENTS.local.md`, `CLAUDE.md`, and existing setup documents under `docs/agents/` or `.docs/agents/`.
- The triage label mapping and whether the `triage` skill is available.
- `GLOSSARY.md`, and relevant ADR directories.

### 2. Present findings and ask

Report what is present and what is missing. Let the user select sections A, B, and C. Use a numbered checklist if the client lacks multi-select. If the user selects nothing, end the run.

Confirm one mode for those sections. Recommend the current mode when it is clear. Otherwise recommend shared when the user owns the repo or the team agrees to commit the guidance. Recommend local when permission is unclear. Then take the selected sections in order and lead with the recommended choice.

| Mode   | References        | Setup documents |
| ------ | ----------------- | --------------- |
| Shared | `AGENTS.md`       | `docs/agents/`  |
| Local  | `AGENTS.local.md` | `.docs/agents/` |

**Section A: Issue tracker.**

> Choose where the project files and reads issues. Keep the existing tracker when it fits.

Ask `setup-issue-tracker` to prepare its draft with the confirmed repo root and mode. Use its confirmed tracker target for the triage section below. If the skill is unavailable, report that dependency and offer to continue with the other sections.

**Section B: Triage labels.**

If `triage` is unavailable, skip this section and preserve any existing label mapping. Use the tracker selected for this run or the repo's existing tracker. Confirm the target if existing guidance is ambiguous. If no tracker is configured, offer to add **Issue tracker** to the run. Skip triage setup if the user declines.

> Do you want to keep the current triage labels? Use the defaults if there is no mapping yet.

The defaults are `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, and `wontfix`. Collect overrides only when the user wants different names. Use the [triage labels template](triage-labels.md) to draft `triage-labels.md` in the selected directory. For an existing GitHub or GitLab target, list its labels before drafting any additions.

Keep the draft instructions in the template only for Backlog.md. Remove the template comments.

**Section C: Domain docs.**

Put the repo's layout and reading rules in `domain.md` in the selected directory. Default to a single context with a root `GLOSSARY.md` and `docs/adr/`. Keep an existing multi-context layout. Propose one only when the repo has several distinct domains. Use a root `GLOSSARY-MAP.md` to point to each context's glossary and relevant ADR directory.

Tell agents to read the relevant glossary and ADRs before exploring. Use the glossary's terms and flag conflicts with existing ADRs. For files that do not exist yet, write the expected paths as code instead of links. Leave new glossaries and ADRs to domain work that has terms or decisions to record. If the repo uses legacy `CONTEXT.md` or `CONTEXT-MAP.md` names, offer to rename them and update their links.

### 3. Confirm and edit

Show one draft of:

- The selected sections of the agent skills block.
- The contents of `issue-tracker.md`, `triage-labels.md`, and `domain.md` for the selected sections.
- Any changes to imports, global discovery rules, Git excludes, or legacy guidance.
- Tracker setup commands and any missing hosted labels to create.

For local mode, check the global user instructions for both clients. Include each missing or outdated rule in the draft:

- **Claude Code:** `CLAUDE.md` in the user's Claude Code config directory (`~/.claude` by default).
- **Codex:** `AGENTS.md` in the user's Codex home (`~/.codex` by default, or `$CODEX_HOME` when set).

Let the user edit the draft before applying it.

### 4. Write

- **Shared:** Save the setup documents under `docs/agents/` and reference them from `AGENTS.md`. Keep one `@AGENTS.md` import at the start of `CLAUDE.md`.
- **Local:** Save the setup documents under `.docs/agents/` and reference them from `AGENTS.local.md`. Add `/.docs/agents/` and `/AGENTS.local.md` to the Git common directory's `info/exclude`. If the local instruction file or any setup document under `.docs/agents/` is tracked, resolve the conflict before writing. Apply the approved rule to both global user instruction files.

Use this global rule for both clients. Update an existing rule in place and preserve unrelated instructions.

```markdown
## Local project setup

When working in a Git repo, check for `AGENTS.local.md` at the repo root. If it exists, read it before using the project setup guidance. Use its sections for the topics they cover. For other topics, read the root `AGENTS.md` if it exists and has not already been loaded.
```

Use this block for new sections. In local mode, replace `docs/agents/` with `.docs/agents/` in each reference. Move any selected inline guidance into its document and replace it with the one-line reference. Preserve unrelated instructions and migrate only the selected documents and references when changing modes. Resolve links inside each document relative to its directory.

```markdown
## Agents workflow

### Issue tracker

[One-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[One-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[One-line summary of the domain docs layout]. See `docs/agents/domain.md`.
```

Apply the approved tracker changes before creating triage labels. For GitHub or GitLab, check the confirmed target and create only approved missing labels with `gh label create` or `glab label create`. Backlog.md and Markdown use the mapping without label creation.

### 5. Done

Use the tracker skill's verification result when it ran. Check that each selected reference points to an existing document in the chosen directory. Check any hosted triage labels you configured. In local mode, confirm that the local documents and `AGENTS.local.md` are ignored and untracked. Check that both clients' active global files contain the rule. Report what completed, what was skipped, and anything that still needs attention.
