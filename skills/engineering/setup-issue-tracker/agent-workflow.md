# Agent workflow rules

These rules apply to every tracker. Copy the part below the line into the guide's **Workflow rules** section.

Adapt it to the chosen trackers:

- Replace each rule's mechanism with the native feature from the procedure file, or its gap convention.
- Drop the `origin:` rules when the two roles use two trackers.
- Drop the triage rules when no triage labels are configured. An item is then ready when it is `To Do` and not a draft.
- Drop the decision rule's second branch when the repo has ADRs, and name the ADR folder.
- Keep the **Link direction** and **Write-back** rules only when the two roles use two trackers or the modes differ.

---

## Categories

Every entry has one category:

- `epic` → `feature` → `task`: the three levels. A child sits one level below its parent.
- `bug` and `chore`: leaf entries. They can be children of any level.

## Relations

- **Parent-child**: the work breakdown.
- **`blocks`**: the blocked entry waits until the blocker is `Done`. When you add a blocker, keep the existing blockers that still apply.
- **`discovered-from`**: you found this work while doing other work. Record the source entry.

## Statuses

`To Do` → `In Progress` → `Done`. Use `Blocked` while the item waits on `needs-info`, `ready-for-human`, or an open blocker.

## Requests and items

- One request maps to one top-level item, an `epic` or a `feature`. The item links to the request.
- When both roles use one tracker, items are children of the request. Do not create a second entry to mirror it.
- Create entries only as items. Humans create requests.
- On a request, add only children and comments. Humans edit, label, and close requests.

## Link direction

Links point from a local entry to a shared entry, or stay in one mode. A shared entry never names a local entry or a local path. Other people cannot open it.

## Write-back

When all items under a request are `Done`, post one comment on the request: a summary, plus links the team can open, such as PRs and commits. Include no local IDs or local paths.

## Triage

- Create an item with `needs-triage` when it is outside the current work, such as a `discovered-from` item.
- Add `needs-info` when a question to a human blocks you.
- Add `ready-for-human` when you need a decision or access you do not have.
- Humans give `ready-for-agent` and `wontfix`.

## Picking the next item

An item is **ready** when it is `To Do`, has no `needs-triage`, `needs-info`, `ready-for-human`, or `wontfix`, and every blocker is `Done`. It also needs `ready-for-agent` on itself, on an ancestor, or on its linked request.

1. Take the ready item with the highest priority: `High`, then `Medium`, then `Low`.
2. Before you start, set it to `In Progress` and set yourself as the assignee. Then no other agent takes it.
3. When the work is verified, set it to `Done`.

## Milestones

Put items in a milestone that a human created. Create, rename, or remove a milestone only when a human tells you to.

## Decisions

Record decisions in the repo's ADRs. When the repo has no ADRs, use the tracker's native decision record.
