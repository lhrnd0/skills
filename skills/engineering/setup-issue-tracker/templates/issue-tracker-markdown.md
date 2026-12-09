# Issue tracker: Markdown

<!-- human -->

## Human tracker: markdown

Requests live as markdown files in `.scratch/`, with `origin:human` in `labels`.

- **Create a request**: write `.scratch/<NN>-<slug>.md` with the front matter below and `labels: [origin:human]`.
- **List requests**: read the files whose `labels` include `origin:human`.
- **Close a request**: set `status: Done`. Only humans close requests.

<!-- /human -->
<!-- agent -->

## Agent tracker: markdown

Items live as markdown files in `.scratch/`, one file per item. <!-- same-tracker -->Every item has `origin:agent` in `labels`.<!-- /same-tracker -->

Each file starts with this front matter. Optional fields: `parent`, `dependencies`, `references`, `milestone`, `assignee`, `draft`.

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
```

- **Create an item**: write `.scratch/<NN>-<slug>.md`. Number from the highest existing `NN` plus one.
- **Create a child**: set `parent: <id>`.
- **Link to the request**: add the request URL or ID to `references`.
- **Record discovered work**: set `draft: true` and make `Discovered from: <id>` the first description line.
- **Set blockers**: add the blocker IDs to `dependencies`. Keep the existing blockers that still apply.
- **Claim an item**: set `status: In Progress` and `assignee: <your-name>`.
- **Comment**: append under `## Comments` at the bottom of the file.
- **Finish**: set `status: Done`.

<!-- /agent -->
