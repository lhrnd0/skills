# Tracker procedure: markdown

Markdown entries live as files under `.scratch/`, one file per entry. Use it for quick work with no tooling.

Markdown can be the agent tracker, and also the human tracker. As the human tracker, it uses the same folder and the `origin:` labels.

## Native features

Markdown has no native features. Every concept uses a gap convention: a front matter field with the same name as in Backlog.md. One set of guidance then works for both trackers, and a later migration to Backlog.md is a copy.

```markdown
---
id: <NN>-<slug>
title: <title>
type: epic | feature | task | bug | chore
status: To Do | In Progress | Blocked | Done
priority: High | Medium | Low
parent: <id>
dependencies: [<id>, ...]
labels: [<label>, ...]
references: [<url-or-path>, ...]
milestone: <name>
assignee: <name>
draft: true
---

Discovered from: <id>

<description>

## Comments
```

- `parent`, `dependencies`, `references`, `milestone`, `assignee`, and `draft` are optional.
- `draft: true` marks a `needs-triage` entry. A human removes it to accept the entry.
- Comments append under `## Comments`, newest last.

## Field map

For a migration into markdown, write each entry as one file with the fields above.

## Explore

- `.scratch/` exists? Then it is already in use; keep its files. Older files may use a `Status:` line instead of front matter; map them.
- `git check-ignore .scratch` and `git ls-files .scratch` to see whether it is ignored or tracked now.

## Ask

### Human tracker

Explain that requests and items share `.scratch/`, told apart by `origin:` labels. Both trackers then have the same mode.

### Agent tracker

Nothing beyond the parent skill.

## Commands

`mkdir -p .scratch`.

- **Shared**: `.scratch/` is committed. If a `.gitignore` rule ignores it, tell the user and remove the rule only with their agreement.
- **Local**: `.scratch/` stays out of git (exclude line below). If files under it are already tracked, tell the user; untracking them (`git rm -r --cached .scratch`) is their call.

## Template

Use [issue-tracker-markdown.md](templates/issue-tracker-markdown.md). Keep the parts for the chosen roles and mode, and remove all markers.

## Exclude lines (local)

`/.scratch/`.

## Labels

Nothing to create: labels are front matter values.

## Verify

- `.scratch/` exists.
- **Local**: `git check-ignore .scratch` prints it.
- **Shared**: `git check-ignore .scratch` prints nothing.
