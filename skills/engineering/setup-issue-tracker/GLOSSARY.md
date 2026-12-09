# Glossary: setup-issue-tracker

Copy the entries that apply to the chosen trackers into the guide's **Terms** section.

**Human tracker**:
The tracker that holds entries humans own, such as bugs, features, and requests.
On a host (GitHub, GitLab) or in the agent tracker's folder.

**Agent tracker**:
The tracker that holds items, the entries agents own while they work.
Backlog.md or markdown.

**Entry**:
Any record in a tracker, whoever owns it.

**Request**:
Informal name for an entry that a human owns.

**Item**:
An entry that an agent owns, at any level.

**Mode**:
Whether this skill commits a tracker's guidance and files.
**Shared** is committed and serves a team. **Local** is excluded through `.git/info/exclude` and serves only the user.
Each tracker has its own mode.

**`origin:human` / `origin:agent`**:
Labels that show who owns an entry.
Used only when both roles use one tracker.

**Category**:
The kind of entry: `epic`, `feature`, `task`, `bug`, or `chore`.
`epic` → `feature` → `task` are the three levels. `bug` and `chore` are leaf entries under any level.

**Relation**:
A link between two entries: parent-child, `blocks`, or `discovered-from`.
`discovered-from` records that an agent found new work while doing other work.

**Status**:
`To Do`, `In Progress`, `Blocked`, or `Done`.

**Milestone**:
A named bucket of entries, such as a release or a phase.
Not an entry: it has no category, children, or comments.

**Triage role**:
One of `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`.

**Native feature**:
A feature the tracker provides itself, such as Backlog.md `--type` or GitHub sub-issues.

**Gap convention**:
The rule this skill uses where a tracker has no native feature, such as the `Discovered from:` line.

**Greenfield**:
A repo with no human tracking and no agent tracking.

**Brownfield**:
A repo with any existing tracking, including a setup made by this skill.

**Migrate**:
Copy the entries of an existing tracker into the new tracker.

**Integrate**:
Keep an existing tracker and map its vocabulary to this skill's vocabulary.
