# Issue tracker: Backlog.md

<!-- human -->

## Human tracker: Backlog.md

Requests live in Backlog.md under `<backlog-directory>`, with the label `origin:human`.

- **Create a request**: `backlog task create "<title>" --type <category> --labels origin:human --desc "<body>"`.
- **List requests**: `backlog task list --plain`, then keep the entries with `origin:human`.
- **Close a request**: `backlog task edit <id> --status Done`. Only humans close requests.

<!-- /human -->
<!-- agent -->

## Agent tracker: Backlog.md

Items live in Backlog.md under `<backlog-directory>`. <!-- same-tracker -->Every item carries the label `origin:agent`.<!-- /same-tracker -->

<!-- shared -->

Share the backlog through normal Git commits and pushes.

<!-- /shared -->
<!-- local -->

Keep the backlog files and item references local.

<!-- /local -->

Run `backlog instructions overview` before working with items.

- **Create an item**: `backlog task create "<title>" --type <category> --priority <priority> --desc "<body>"`<!-- same-tracker --> with `--labels origin:agent`<!-- /same-tracker -->.
- **Create a child**: add `--parent <id>`.
- **Link to the request**: add `--ref <request-url-or-id>`, or `backlog task edit <id> --add-ref <ref>`.
- **Record discovered work**: create the item with `--draft` and make `Discovered from: <id>` the first description line.
- **Set blockers**: `backlog task edit <id> --dep <comma-separated-blocker-ids>`. Include the existing blockers that still apply.
- **Read an item**: `backlog task view <id> --plain`.
- **List items**: `backlog task list --plain`. List the triage queue with `backlog draft list`.
- **Claim an item**: `backlog task edit <id> --status "In Progress" --assignee <your-name>`.
- **Add or remove labels**: `backlog task edit <id> --add-label <label>` or `--remove-label <label>`.
- **Comment**: `backlog task edit <id> --comment "<text>"`.
- **Milestone**: `backlog task edit <id> --milestone <name>`, with a name from `backlog milestone list`.
- **Finish**: `backlog task edit <id> --status Done`.
  <!-- no-adr -->
- **Record a decision**: `backlog decision create "<title>" --context "<text>" --decision "<text>" --consequences "<text>"`.
  <!-- /no-adr -->

<!-- /agent -->
