<!-- seed: mattpocock/skills setup-matt-pocock-skills v1.3.1/triage-labels.md. Drop this line when writing. -->

# Triage Labels

This table maps the five canonical triage roles to labels in the issue tracker.

| Label in mattpocock/skills | Label in our tracker | Meaning |
| --- | --- | --- |
| `needs-triage` | `needs-triage` | Maintainer needs to evaluate the issue |
| `needs-info` | `needs-info` | More information is required |
| `ready-for-agent` | `ready-for-agent` | Fully specified and ready for an agent |
| `ready-for-human` | `ready-for-human` | Requires human implementation or access |
| `wontfix` | `wontfix` | The issue will not be addressed |

<!-- backlog -->

In Backlog.md, a task that needs triage is a draft. Use `backlog draft promote <id>` to accept it.

<!-- /backlog -->

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

Edit the "Label in our tracker" column to match whatever vocabulary you actually use.
