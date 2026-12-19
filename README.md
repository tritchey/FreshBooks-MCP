# FreshBooks MCP

An MCP server that connects Claude Code to a FreshBooks account for time entries,
expenses and draft invoices, plus two companion skills: `hours-report`, which estimates attended hours from Claude Code session
transcripts, and `freshbooks-timesheet`, which turns those hours into FreshBooks time
entries — with a human review step before anything is pushed.

## Pieces

- **`src/freshbooks_mcp/`** — Python MCP server (FastMCP, stdio). OAuth2 against the
  FreshBooks API; tools for projects, clients, expense categories, and idempotent
  time-entry and expense upserts, and draft invoices built from logged time.
- **`skills/hours-report/`** — Claude Code skill (with `scripts/session_hours.py`) that
  reconstructs attended time per day and per project from `~/.claude/projects/*/*.jsonl`,
  separating it from session wall-clock and rounding to billable increments. Usable on
  its own; `freshbooks-timesheet` depends on it. This repo is where it is maintained; the
  ATeam-MCP plugin carries a byte-identical copy, because Claude Code plugins have no
  dependency mechanism and a skill that invokes another skill's script must bundle it.
- **`skills/freshbooks-timesheet/`** — Claude Code skill that orchestrates:
  hours-report → label→project mapping → proposed-entries table → approval → `log_time`.
- **`~/.freshbooks-mcp/`** — local state: OAuth tokens, label→project mapping, and
  ledgers of the time-entry, expense and invoice ids this tool created (so re-syncs update
  instead of duplicate, and hand-entered records are never touched).

## Setup

### 1. Create a FreshBooks app (one time)

1. Go to <https://my.freshbooks.com/#/developer> and create an application.
2. Scopes: `user:profile:read`, `user:clients:read`, `user:projects:read`,
   `user:time_entries:read`, `user:time_entries:write`, `user:expenses:read`,
   `user:expenses:write`, `user:invoices:read`, `user:invoices:write`.
   Existing installs: the invoice scopes are new in 0.3.0. Add them to the app in the
   developer portal, then reconnect (`get_auth_url` → `submit_auth_code`, step 4) so the
   token carries them.
3. Redirect URI: `https://localhost:8414/callback` (it never needs to serve anything —
   FreshBooks requires an HTTPS URI, and the auth flow copies the code from the address bar).
4. Note the **Client ID** and **Client Secret**.

### 2. Store the app credentials

Create `~/.freshbooks-mcp/credentials.json` (mode 0600):

```json
{"client_id": "<your-client-id>", "client_secret": "<your-client-secret>"}
```

(Alternatively set `FRESHBOOKS_CLIENT_ID` / `FRESHBOOKS_CLIENT_SECRET` env vars on the
server registration. `redirect_uri` defaults to `https://localhost:8414/callback`; add
it to the JSON only if your app registered something else.)

### 3. Install the plugin

The MCP server and both skills ship as one Claude Code plugin. This repo is its own
marketplace, so a clone is all anyone needs:

```bash
git clone git@github.com:tritchey/FreshBooks-MCP.git
claude plugin marketplace add ./FreshBooks-MCP
claude plugin install freshbooks
```

The repo is private, so this stays between people who already have access to it; nothing
is published anywhere public. Restart Claude Code afterwards to pick up the server.

Requires [`uv`](https://docs.astral.sh/uv/) on `PATH` — the server is launched with
`uv run --directory ${CLAUDE_PLUGIN_ROOT}`, which resolves wherever the plugin landed.
Step 2's credentials live in `~/.freshbooks-mcp/`, outside the plugin, so they survive
installs and updates.

> **Upgrading from the symlink setup?** Remove the old wiring first, or you get duplicate
> skills and two `freshbooks` servers:
>
> ```bash
> claude mcp remove --scope user freshbooks
> rm ~/.claude/skills/freshbooks-timesheet ~/.claude/skills/hours-report
> ```
>
> Removing the `hours-report` symlink is safe once the ATeam-MCP plugin is installed too —
> it carries its own copy, and nothing references the `~/.claude/skills/` path any more.

### 4. Authenticate (one time, and again only if tokens are lost)

In a Claude Code session: ask Claude to connect to FreshBooks. It calls `get_auth_url`;
open the URL, approve, and the browser lands on the (non-loading) redirect page — copy
the `code=` value from the address bar and give it to Claude, which calls
`submit_auth_code`. `whoami` confirms the connection. Tokens auto-refresh from then on;
refresh tokens are single-use, so the server persists each new pair atomically.

Scopes are bound to the app, and a token only carries the scopes the app had when it was
issued. After adding scopes to an existing app (the expenses scopes, say), repeat this
step so a new token is issued with them; until then the expense tools fail with an
`insufficient_scope` error that says which scope is missing.

### 5. Working on the plugin itself

Plugin installs are copies, so edits in the repo will not show up in an installed plugin.
For development, skip the install and symlink instead:

```bash
mkdir -p ~/.claude/skills
for s in hours-report freshbooks-timesheet; do
  ln -s "$(pwd)/skills/$s" ~/.claude/skills/$s
done
claude mcp add --scope user freshbooks -- uv run --directory "$(pwd)" freshbooks-mcp
```

`${CLAUDE_PLUGIN_ROOT}` is unset under this arrangement, so the skills find the hours-report
script through `${CLAUDE_SKILL_DIR}` instead. Validate manifest changes with
`claude plugin validate . --strict`.

## Use

> "Update my FreshBooks timesheets for last week."

Claude runs the hours-report skill, maps project labels to FreshBooks projects (asking
once per new label), shows the proposed entries (day × project × hours × note, marked
create/update/no-change), and pushes only after approval.

> "Log a $45 Uber to the airport on Sep 1 as a travel expense billed to Acme."

Claude picks the category from `list_expense_categories`, resolves the client through the
same label→project mapping, and calls `log_expenses` with a `ref` so a later correction
updates that expense instead of creating a second one.

## Tools

| Tool | Purpose |
|------|---------|
| `get_auth_url` / `submit_auth_code` | OAuth connect flow |
| `whoami` | Auth health check; identity + business |
| `list_projects` / `list_clients` | Account data, for building the mapping |
| `get_mapping` / `set_mapping` | hours-report label → FreshBooks project |
| `list_services` | A project's services (FreshBooks' tasks), to pick the one an entry is logged against |
| `list_time_entries` | What's logged in a range, with its `service_id`, flagged if created by this tool |
| `log_time` | Idempotent upsert of per-day entries (create/update/unchanged per entry); each entry may name its `service` or `service_id` |
| `delete_time_entry` | Delete — refuses entries this tool didn't create |
| `list_expense_categories` | Expense categories with their `Parent > Name` paths, for picking one by name, path or id |
| `list_expenses` | Expenses in a date range, flagged if created by this tool |
| `log_expenses` | Idempotent upsert of expenses keyed by `ref` (create/update/unchanged per entry) |
| `delete_expense` | Soft-delete — refuses expenses this tool didn't create |
| `list_invoices` / `get_invoice` | Invoices (filter by create date, client, status), flagged if created by this tool; `get_invoice` adds lines and their linked time-entry ids |
| `create_invoice` | Draft invoice from explicit lines; optional `ref` makes a repeat a no-op |
| `create_invoice_from_time` | Draft invoice from a project's unbilled billable time in a date range |
| `mark_invoice_sent` | Draft → sent; status only, never emails anyone |
| `delete_invoice` | Soft-delete — refuses invoices this tool didn't create |

## Invoices

- `create_invoice(lines, client_id | label, ...)` and `create_invoice_from_time(started_from,
  started_to, label | project_id, line_style="per_entry" | "single", ...)` always create a
  **Draft**. Pass `mark_as_sent=True`, or call `mark_invoice_sent` later, to flip the status
  to sent. No tool in this server emails an invoice; send it from FreshBooks yourself.
- `create_invoice_from_time` uses the project's hourly rate (fixed-price projects are
  refused) and skips non-billable and already-billed entries. `per_entry` makes one line
  per entry; `single` groups by service the way FreshBooks' UI does
  ("(Project) First Last – Oct 1, 2026 - Oct 15, 2026").
- Lines are tied to their time entries through `modern_time_entries`, which should flip
  the entries' `billed` flag. This is best-effort: if FreshBooks rejects the linkage the
  invoice is created without it (`linked: false`), and `billed_after` reports how many
  entries FreshBooks now shows as billed.
- `~/.freshbooks-mcp/invoice_ledger.json` maps a ref to each invoice this tool created
  (`time|<project_id>|<from>|<to>` for time-based ones), so a repeat call returns
  `exists` instead of a duplicate, and `delete_invoice` only touches those.

## Safety properties

- Time entries, expenses and invoices not created by this tool (not in a ledger) are never updated
  or deleted. Invoices are created as drafts and never emailed.
- Re-running a sync for an overlapping range updates in place; no duplicates.
- Token/state files live outside the repo with 0600 permissions; nothing secret is committed.

## Development

```bash
uv sync
uv run pytest
claude plugin validate . --strict     # both manifests
```

### hours-report is copied into ATeam-MCP

`skills/hours-report/` is maintained here and vendored into the ATeam-MCP plugin. The two
are byte-identical, so drift shows up as any output at all from:

```bash
diff -r skills/hours-report ../ATeam-MCP/skills/hours-report
```

After changing it here, copy it over and commit in both repos.
