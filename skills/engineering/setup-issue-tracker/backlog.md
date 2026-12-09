# Tracker procedure: Backlog.md

Backlog.md stores entries as Markdown files with YAML front matter. In shared mode, Git commits carry the entries and the config. In local mode, Git excludes them.

Backlog.md can be the agent tracker, and also the human tracker. As the human tracker, it uses the agent tracker's folder and the `origin:` labels.

## Native features

| Concept              | Native feature                                                                       |
| -------------------- | ------------------------------------------------------------------------------------ |
| Category             | `--type`, from the configured task types                                             |
| Parent-child         | `--parent <id>`; child IDs look like `TASK-10.1`                                     |
| `blocks`             | `--dep <ids>` / `--depends-on <ids>`; `--clear-deps` on edit                         |
| Link to a request    | `--ref <url-or-path>`, repeatable; `--add-ref` / `--remove-ref` on edit              |
| Status               | `--status`, from the configured statuses                                             |
| Priority             | `--priority`, from the configured priorities `High, Medium, Low`                     |
| Labels               | `--labels`; `--add-label` / `--remove-label` on edit                                 |
| `needs-triage` queue | Drafts: `--draft`, `backlog draft list`, `backlog draft promote <id>`                |
| Milestone            | `--milestone <name>`; `backlog milestone list`                                       |
| Decision             | `backlog decision create`, with `--context`, `--decision`, `--consequences`          |

Gap conventions:

- **`discovered-from`**: the first description line is `Discovered from: <id>`.
- **Owner**: `origin:human` / `origin:agent` labels, only when both roles use Backlog.md.

`backlog doc` stays unused. Project docs stay in the repo docs.

## Field map

For a migration into Backlog.md, map each entry: category → `--type`, parent → `--parent`, blockers → `--dep`, links → `--ref`, labels → `--labels`, status and priority to the configured values.

## Explore

- Run `backlog --version`. If the CLI is missing, tell the user and ask before installing it.
- Look for `backlog/config.yml`, `.backlog/config.yml`, and `backlog.config.yml`. A root config can set a custom folder through `backlog_directory`.
- If a backlog exists, record its folder and config paths. Check both paths with `git ls-files` and `git check-ignore`.
- For an existing setup, read `backlog config get filesystemOnly`, `backlog config get statuses`, and the configured task types. Confirm that `backlog task list --plain` reads its entries.
- Check for entries with `origin:` labels. They show a human tracker in the same folder.

## Ask

### Human tracker

Explain that requests and items share one folder, told apart by `origin:` labels. Both trackers then have the same mode.

### Agent tracker

For shared mode, explain that anyone with access to the pushed commits can read the items. For local mode, explain that `--no-git` disables Backlog.md Git integration, and the exclude rule keeps its files out of Git.

If an existing setup needs files untracked or a shared ignore rule changed, include that change in the draft. Explain that pushed files remain in Git history.

## Commands

For a new setup, run the command for the chosen mode from the repo root. The parent skill writes the agent guidance, so the CLI skips its own agent setup.

- **Shared**: `backlog init "<project>" --defaults --integration-mode none --backlog-dir backlog --config-location folder`. Track `backlog/`, including `backlog/config.yml`, in Git.
- **Local**: add `/.backlog/` to the Git common directory's `info/exclude`, then run `backlog init "<project>" --defaults --integration-mode none --backlog-dir .backlog --config-location folder --no-git`.

Then edit the config:

- **New setup**: set the task types to exactly `epic, feature, task, bug, chore`. Set the statuses to `To Do, In Progress, Blocked, Done`.
- **Existing setup**: keep the current types and statuses. Map them to the categories and statuses in the guide, for example `enhancement` → `feature`.
- Set `backlog config set filesystemOnly true` for local mode or `backlog config set filesystemOnly false` for shared mode.
- Keep `autoCommit` off. Share entries by committing and pushing the Markdown files and config. `remoteOperations` controls remote branch reads. It does not publish entries.

For an existing setup, keep the current folder, configuration path, and entries. Apply the approved tracking changes to those paths. Remove local exclude rules for those paths when switching to shared mode.

**Level test**: create an `epic`, a `feature` with `--parent` set to the epic, and a `task` with `--parent` set to the feature. Confirm that `backlog task view <id> --plain` shows each parent. Then archive the three test entries. If the third level fails, stop and tell the user. Do not use milestones as a workaround.

## Template

Use [issue-tracker-backlog.md](templates/issue-tracker-backlog.md). Replace `<backlog-directory>` with the actual folder. Keep the parts for the chosen roles and mode, and remove all markers.

## Exclude lines (local)

Exclude the actual folder with a root-relative rule such as `/.backlog/`. If the config lives outside that folder, also exclude its path, such as `/backlog.config.yml`.

## Labels

Backlog.md accepts labels on entries without pre-creating them. Use the configured triage mapping and the `origin:` labels.

## Verify

- `backlog instructions overview` and `backlog task list --plain` succeed.
- `backlog config get autoCommit` prints `false`.
- The level test passed, or the user was told it failed.
- The configured statuses include a blocked status, or the guide maps one.
- **Shared**: `backlog config get filesystemOnly` prints `false`. Confirm the config and entry paths are tracked or can be staged.
- **Local**: `backlog config get filesystemOnly` prints `true`. Confirm `git check-ignore` covers the config and entry paths, and `git ls-files` lists none of them.
