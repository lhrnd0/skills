---
name: setup-issue-tracker
description: "Set up, switch, or repair a repo's human tracker and agent tracker, each in shared or local mode, in greenfield or brownfield repos. Use from /setup-project or when configuring Backlog.md, GitHub, GitLab, or markdown issue tracking."
---

# Setup Issue Tracker

A repo gets two trackers:

- The **human tracker** holds the entries that humans own: bugs, features, and requests.
- The **agent tracker** holds **items**: the entries that agents own while they work.

Each tracker has its own **mode**. Read [GLOSSARY.md](GLOSSARY.md) for every term in this skill. Read [agent-workflow.md](agent-workflow.md) for the rules that the written guidance carries.

This is a prompt-driven skill, not a script. Explore, present what you found, confirm with the user, then write.

## Modes

Mode controls only what this skill writes to Git. Entries on a host such as GitHub are visible to everyone with access, in both modes.

|                    | shared                                 | local                                                  |
| ------------------ | -------------------------------------- | ------------------------------------------------------ |
| Audience           | A team                                 | Only the user                                          |
| Contribution guide | `CONTRIBUTING.md`                      | `.docs-local/CONTRIBUTING.md`                          |
| Tracker pointer    | `AGENTS.md` under `## Agents workflow` | Global instructions direct the agent to `.docs-local/` |
| Project import     | `CLAUDE.md` imports `AGENTS.md`        | None                                                   |
| Excluded from git  | Nothing                                | `.docs-local/` and the tracker's own paths             |

Allowed combinations:

| Human tracker | Agent tracker | Typical case                                            |
| ------------- | ------------- | ------------------------------------------------------- |
| shared        | shared        | The user's own repo, with a team                        |
| shared        | local         | A team repo, where the user's agent items stay private  |
| local         | local         | Someone else's repo, used only by the user              |

Block **local human + shared agent**. Committed items would link to private entries; see **Link direction** in [agent-workflow.md](agent-workflow.md).

## Trackers per role

| Role          | Choices                                                     | Default                                                          |
| ------------- | ----------------------------------------------------------- | ---------------------------------------------------------------- |
| Human tracker | [GitHub](github.md), [GitLab](gitlab.md), the agent tracker | The host of the repo's remote; otherwise the agent tracker       |
| Agent tracker | [Backlog.md](backlog.md), [markdown](markdown.md)           | Backlog.md                                                       |

- A **local** human tracker is always the agent tracker, in the same folder.
- When both roles use one tracker, both modes must match. Every entry then carries `origin:human` or `origin:agent`. With two trackers, the tracker shows the owner, so use no `origin:` label.
- **Native first**: use each native feature of the chosen tracker. Use a convention of this skill only where the tracker has no native feature. Each procedure file lists the native features and the gap conventions.

## Process

### 1. Explore

Read whatever exists; assume nothing:

- `git rev-parse --show-toplevel` and `git rev-parse --git-common-dir`. Not a git repo → stop and tell the user: local mode needs `.git/info/exclude`, and every tracker here assumes git.
- `git remote -v`: which hosts (GitHub, GitLab, other), and which remotes belong to the user.
- Human tracking: open issues on the host (`gh issue list --limit 5`, `glab issue list --per-page 5`), and links in the README or `CONTRIBUTING.md` to other trackers, such as Jira or Radar.
- Agent tracking: `backlog/config.yml`, `.backlog/config.yml`, `backlog.config.yml`, `.beads/`, `.scratch/`, `TODO.md`, and task files that agent instructions mention.
- Guidance from this skill: tracker sections in `CONTRIBUTING.md` and `.docs-local/CONTRIBUTING.md`, the `## Agents workflow` block in `AGENTS.md`, and the import in `CLAUDE.md`.
- Legacy setups: `.issue-tracker/issue-tracker.md`, `docs/agents/issue-tracker.md`, their label documents, `## Agent skills` blocks, and tracker text in `AGENTS.override.md`, `CLAUDE.local.md`, or `AGENTS.local.md`.
- ADRs: `docs/adr/`, `docs/decisions/`, `adr/`, or ADR links in the docs. The result decides where agents record decisions.
- `<git-common-dir>/info/exclude`, and how Git tracks each path found (`git ls-files`, `git check-ignore`).
- Is the `triage` skill installed (a `triage` skill folder, or `triage` among your available skills)?

Done when each sign found is listed with its evidence and sorted into human tracking or agent tracking.

### 2. Classify and present

- **Greenfield**: no human tracking and no agent tracking.
- **Brownfield**: anything else. A setup made by this skill is brownfield too; offer **keep**, **repair**, or **switch** for each tracker (see **Switching**).

Before any question, report: each tracker found with its evidence, its role, its mode, and where its guidance lives. Say what is missing.

### 3. Ask the human tracker

Ask the mode first. Explain both choices:

> **shared**: the guidance is committed. Every collaborator's agent reads the same rules. Use it for repos you own or where the team agrees to these files.
>
> **local**: the guidance stays on this machine through `.git/info/exclude`. Only you use it. Run the setup again on each machine.

Recommend **shared** when the user owns the repo, **local** otherwise.

Then ask the tracker. **Local** → the agent tracker, so skip the question. **Shared** → propose the tracker in use; greenfield → the host of the remote, or the agent tracker when no host remote exists.

Run the **Human tracker** part of the procedure file: its **Explore** and **Ask**.

### 4. Ask the agent tracker

Ask the mode. When the human tracker is local, offer only **local** and say why. Greenfield → recommend **shared** in `backlog/`.

Ask the tracker. Propose the agent tracker in use; otherwise Backlog.md. Offer markdown when the user wants no tooling.

Run the **Agent tracker** part of the procedure file: its **Explore** and **Ask**.

### 5. Migrate or integrate (brownfield only)

For each existing tracker in scope, ask: **migrate** its entries into the new tracker, or **integrate** and keep it.

- Agent tracking (Backlog.md, `.beads/`, `.scratch/`, `TODO.md`): ask.
- Human tracking in the repo, such as markdown files: ask.
- Human tracking on a host (GitHub, GitLab, Jira, Radar): always integrate. Entries stay on the host.

**Migrate**: map each entry with the **Field map** in the target procedure file. Add `Migrated from: <old-id>` as the first description line. Keep the old files until the user approves their removal.

**Integrate**: keep the tracker as it is. Map its categories, statuses, and labels to the vocabulary in [agent-workflow.md](agent-workflow.md), and record the map in the guide.

### 6. Optional triage skill and labels

Triage applies to human entries and agent items.

If `triage` is missing, offer [Matt Pocock's triage skill](https://github.com/mattpocock/skills/tree/main/skills/engineering/triage).
Explain that it helps classify entries and prepare briefs for agents. Ask whether the user wants to install it.
If they accept, use the available skill installer and include the skill's supporting files.
Respect the agent tracker's mode: keep a local installation outside tracked project files or exclude its new paths.
Verify that `triage` is available before configuring its labels.
If they decline or installation fails, skip label configuration and continue.

When `triage` is available, ask:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five roles in [agent-workflow.md](agent-workflow.md), each label equal to its name. Only on **no**, collect the overrides so `triage` reuses existing labels instead of creating duplicates. On a host, map the roles to existing labels first.

### 7. Draft and confirm

Show the user a draft of every write:

- The guide section for each mode in use, laid out as in **Guide layout**.
- **Shared**: the `## Agents workflow` block in `AGENTS.md` and the import in `CLAUDE.md`.
- **Local**: check whether the global instructions already direct agents to `.docs-local/`. If the rule is missing, include it in the draft.
- The category, status, and label maps, and the labels to create.
- Any migration and any legacy repair.
- The exclude lines (local).
- The tracker commands from each procedure's **Commands** section.

Let them edit before anything is written.

### 8. Write

#### Guide layout

Find a suitable existing section in the guide for each mode before creating one. Use its purpose, not an exact heading match. Create `## Issue tracker` only when no suitable section exists. Create the guide if absent. Preserve unrelated content and existing heading structure.

```markdown
## Issue tracker

### Terms
### Human tracker
### Agent tracker
### Workflow rules
### Triage labels
```

- **Terms**: copy the [GLOSSARY.md](GLOSSARY.md) entries that apply to the chosen trackers. The repo cannot read this skill's folder.
- **Human tracker** and **Agent tracker**: the `human` and `agent` parts of the chosen templates in [templates/](templates/). When both roles use one tracker, merge the two parts under one heading.
- **Workflow rules**: the repo part of [agent-workflow.md](agent-workflow.md). Drop each rule for a feature the trackers lack, and write the gap convention instead.
- **Triage labels**: from [templates/triage-labels.md](templates/triage-labels.md), only when step 6 configured labels. Preserve existing label mappings when step 6 skipped.

When the modes differ (shared human, local agent):

- `CONTRIBUTING.md` gets **Human tracker** and **Triage labels**.
- `.docs-local/CONTRIBUTING.md` gets **Terms**, **Agent tracker**, and **Workflow rules**. It links to the shared sections and does not copy them.

Template markers decide which text to keep:

- `human` / `agent`: keep the parts for the roles this tracker has.
- `shared` / `local`: keep the part for the tracker's mode.
- `same-tracker`: keep only when both roles use one tracker.
- `no-adr`: keep only when the repo has no ADRs.
- A feature name, such as `epics` or `issue-types`: keep only when its native check passed. `no-<feature>` is the gap convention: keep it only when the check failed.

Adapt the templates to this repo (names, remotes, paths) and drop each `<!-- seed: ... -->` line and every marker. Nest template headings beneath the selected section and omit document frontmatter. Resolve links relative to the guide's directory, including links from `.docs-local/` to shared documentation.

#### Pointers

**Shared**: write the tracker pointer to `AGENTS.md`. Set `@AGENTS.md` as the first line of `CLAUDE.md`. Keep one copy of the import and preserve other content. Update an existing `## Agents workflow` block in place.

```markdown
## Agents workflow

### Issue tracker

[one line: where human entries and agent items live]. See [issue tracker](tracker-target).
```

Use the actual section anchors. In mixed modes, the shared pointer names only the human tracker.

**Local**: use the approved global rule for discovery. The global rule directs agents to check `.docs-local/` at the project root. For issue tracking, use the local guide's tracker section when present. Otherwise, follow the project's shared tracker guidance. Create no project instruction file for local discovery.

Then run each procedure's **Commands** and **Labels** sections.

**Local**: add `/.docs-local/` and the tracker's **Exclude lines** to `<git-common-dir>/info/exclude`. Add only missing entries. Worktrees share these rules.

### 9. Verify

Done when every check passes:

- The mode combination is allowed.
- Each guide holds its sections once, laid out as in **Guide layout**.
- Guidance links resolve to the actual documents and section anchors; no references point to removed documents.
- No shared file links to a local entry or a local path.
- **Shared**: the tracker pointer exists once in `AGENTS.md`. `CLAUDE.md` starts with `@AGENTS.md`, present exactly once.
- **Local**: the global rule points to the local guide. `git status --porcelain` lists none of the local paths, and `git check-ignore` prints each one.
- **Shared**: `git status --porcelain` lists only the written paths and the trackers' setup files.
- **Local**: shared contribution guidance remains unchanged, except during an approved shared-to-local migration.
- Imports resolve when their targets exist; no import cycle exists.
- Existing unrelated content remains intact.
- Each procedure's **Verify** checks pass.

### 10. Report

Tell the user, for each tracker: its role, mode, and where its guidance lives. List the commands that ran, the labels created, and any entries migrated. In shared mode, list the files ready to commit. In local mode, identify the global rule and the local guide it points to.

## Switching

Ask migrate or integrate for the old tracker, as in step 5. Preserve existing entries unless the user requests a migration or removal.

- **shared → local**: move the tracker's guide sections into `.docs-local/CONTRIBUTING.md`. Remove its shared pointer and preserve unrelated instructions. Verify global discovery and add the exclude lines. Explain that removing tracked guidance requires a commit. When the human tracker switches to local, the agent tracker must switch too.
- **local → shared** for the agent tracker needs a shared human tracker. Refuse **local human + shared agent**.
- **local → shared**: merge the local sections into `CONTRIBUTING.md`. Add the shared pointer and import. Remove the local sections and preserve unrelated local content. Remove exclude lines only for paths no longer used locally.

Then re-run the procedure. For Backlog.md and markdown, check how Git tracks the entry files.

## Legacy setups

When repairing a legacy setup, merge its tracker and label documents into the guide for the chosen mode.
Move tracker guidance from legacy local instruction files into that guide. Remove the old tracker pointers and imports added solely for the tracker setup.
Rename a legacy `## Agent skills` block to `## Agents workflow`. Move tracker instructions from `CLAUDE.md` to `AGENTS.md`.
Preserve unrelated instructions and the imports they need. If a local instruction file has no remaining instructions, remove it and its unused exclude line.
Update or remove references before deleting the old documents. Remove a legacy directory only if empty.
Remove the old `.issue-tracker/` exclude line only when that directory no longer needs exclusion.
