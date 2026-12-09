<!-- seed: mattpocock/skills setup-matt-pocock-skills v1.3.1/triage-labels.md. Drop this line when writing. -->

# Triage Labels

The skills speak in terms of five canonical triage roles. This table maps those roles to the actual label strings used in this repo's trackers. The roles apply to requests and to items.

| Label in mattpocock/skills | Label in our tracker | Meaning                                  | Given by        |
| -------------------------- | -------------------- | ---------------------------------------- | --------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this entry  | Humans, agents  |
| `needs-info`               | `needs-info`         | Waiting on a human for more information  | Humans, agents  |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  | Humans only     |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation or access  | Humans, agents  |
| `wontfix`                  | `wontfix`            | Will not be actioned                     | Humans only     |

<!-- backlog -->

In Backlog.md, a `needs-triage` item is a draft. A human accepts it with `backlog draft promote <id>`.

<!-- /backlog -->

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

Edit the "Label in our tracker" column to match whatever vocabulary you actually use.
