![Visitt](./assets/logo.svg)

# Visitt MCP Plugin

Official [Visitt](https://www.visitt.io) Model Context Protocol (MCP) plugin for connecting AI assistants to your commercial real estate operations.

Search, analyze, and act on properties, buildings, floors, suites, tenants, contacts, inspections, documents, and work orders directly from **Claude**, **ChatGPT & Codex**, **Microsoft Copilot**, **Grok**, **Cursor**, and **GitHub Copilot** — scoped strictly to your signed-in Visitt user permissions.

- **Remote MCP Server URL:** `https://mcp.visitt.io/mcp`
- **Authentication:** OAuth 2.0 with PKCE (`mcp:read`, `mcp:write`)

---

## Quick Setup

### Claude & Claude Code

- **Claude.ai / Claude Desktop:** Install directly from the [Claude Directory](https://claude.ai/directory/visitt) — or open **Settings → Connectors**, search for **Visitt** (or add custom MCP connector `https://mcp.visitt.io/mcp`), and sign in with your Visitt account. On Claude for Work / Enterprise, an organization Owner enables the connector once and team members sign in with their own Visitt accounts.
- **Claude Code:** Install from the [Claude Directory](https://claude.ai/directory/visitt) or load this repository directly, then run `/mcp` to complete OAuth sign-in.

### ChatGPT & Codex

- **ChatGPT / Codex Directory:** Install directly from [Visitt on ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b10100d7f448191ac718ac46138a593) — or open **Plugins**, search for **Visitt**, click **Install**, and sign in with your Visitt account.
- **Custom MCP connection:** Add `https://mcp.visitt.io/mcp` under **Plugins → Add custom MCP server** (OAuth Dynamic Client Registration is supported automatically).

### Microsoft 365 Copilot

Microsoft 365 administrators can enable the Visitt connector in the Microsoft 365 / Teams Admin Center so licensed users can query Visitt operations from Microsoft 365 Copilot using their individual Visitt credentials. Contact [support@visitt.io](mailto:support@visitt.io) for tenant onboarding assistance.

### Grok

Install directly from this repository in Grok Build:

```bash
grok plugin install https://github.com/visittio/visitt-mcp --trust
```

Or add `https://mcp.visitt.io/mcp` as an HTTP MCP server and complete the Visitt OAuth sign-in prompt.

### Cursor

- **One-click install:** [Install Visitt MCP in Cursor](https://cursor.com/en/install-mcp?name=visitt&config=eyJ1cmwiOiJodHRwczovL21jcC52aXNpdHQuaW8vbWNwIn0%3D)
- **Cursor Marketplace:** Search for **Visitt** in **Cursor Settings → Plugins**, or paste the deeplink directly:

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=visitt&config=eyJ1cmwiOiJodHRwczovL21jcC52aXNpdHQuaW8vbWNwIn0%3D
```

After installing, click **Connect** and sign in with your Visitt account.

### GitHub Copilot & VS Code

- **One-click install in VS Code:** [Install Visitt MCP in VS Code](https://vscode.dev/redirect/mcp/install?name=visitt&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.visitt.io%2Fmcp%22%7D)
- Or add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "visitt": {
      "type": "http",
      "url": "https://mcp.visitt.io/mcp"
    }
  }
}
```

---

## Available Tools

Every tool declares standard MCP annotations (`title`, `readOnlyHint`, `destructiveHint`, `idempotentHint`, and `openWorldHint`) so AI clients clearly distinguish read-only queries from write actions and prompt for confirmation before modifying records.

### Session Context
- `get_context` *(read-only)* — Returns the signed-in user, role, granted permissions, session scope (`read only` or `read and write`), timezone, and accessible properties.

### Properties, Buildings & Spaces
- `list_properties` *(read-only)* — Search and paginate properties accessible to the user.
- `get_property` *(read-only)* — Retrieve full details for a single property by ID, name, or Visitt URL.
- `list_buildings` *(read-only)* — List and filter buildings across properties.
- `get_building` *(read-only)* — Retrieve details for a single building.
- `list_sites` *(read-only)* — List and filter floors, suites/units, and common areas.
- `get_site` *(read-only)* — Retrieve details for a single floor, suite, or common area.

### Work Orders
- `list_work_orders` *(read-only)* — Filter and paginate work orders by property, building, status, priority, category, assignee, tenant, or date range.
- `get_work_order` *(read-only)* — Retrieve full details for a single work order by number, ID, or Visitt link.
- `list_work_order_activity` *(read-only)* — Read status updates, comments, assignments, and history on a work order.
- `aggregate_work_orders` *(read-only)* — Count and group work orders by property, status, priority, category, or assignee for operational reporting.
- `save_work_order` *(write)* — Create a new work order or update an existing work order's status, priority, assignee, due date, category, or description.

### Inspections & Preventive Maintenance
- `list_inspection_schedules` *(read-only)* — List recurring inspection and preventive maintenance schedules.
- `get_inspection_schedule` *(read-only)* — Retrieve details for a single inspection schedule.
- `list_inspection_occurrences` *(read-only)* — List open, completed, or missed inspection occurrences.
- `get_inspection_occurrence` *(read-only)* — Retrieve details and checklist responses for a single inspection occurrence.
- `aggregate_inspection_occurrences` *(read-only)* — Count and group inspection occurrences (for example completion rates or missed inspections by property).

### Tenants & Contacts
- `list_tenants` *(read-only)* — Search and filter tenant companies and occupants.
- `get_tenant` *(read-only)* — Retrieve details and leased spaces for a single tenant.
- `list_contacts` *(read-only)* — Search and filter tenant contacts.
- `get_contact` *(read-only)* — Retrieve details for a single contact.

### Documents & Staff Users
- `list_documents` *(read-only)* — Search and filter property, building, tenant, and vendor documents (including expiration dates).
- `get_document` *(read-only)* — Retrieve metadata and links for a single document.
- `aggregate_documents` *(read-only)* — Count and group documents by status, type, or property.
- `list_users` *(read-only)* — List property managers, engineers, and staff users within accessible properties.
- `get_user` *(read-only)* — Retrieve details for a single staff user.

---

## Example Prompts

- *"Summarize all open high-priority work orders created in the last 7 days grouped by property."*
- *"Which properties had missed preventive maintenance inspections last month?"*
- *"Find all documents expiring in the next 30 days across our downtown buildings."*
- *"Show the activity timeline on work order #10482."*
- *"Create a work order in One Financial Plaza for a leaking valve in the B2 mechanical room — confirm the details with me first."*

---

## Authentication, Permissions & Data Handling

- **OAuth 2.0 Sign-In:** This plugin contains no API keys, secrets, or executable code. Connecting opens Visitt's OAuth 2.0 consent flow (supporting SSO / WorkOS where configured for your organization) and issues a scoped token for `https://mcp.visitt.io/mcp`.
- **Role & Property Scoping:** Every tool call executes strictly under the authenticated Visitt user's account, property assignments, feature flags, and role permissions. Users cannot read or modify records outside their Visitt access scope.
- **Read vs. Write Consent:** During Visitt OAuth consent, users can grant read-only access (`mcp:read`) or read-and-write access (`mcp:read` + `mcp:write`). Write tools require `mcp:write` and user confirmation.
- **Data Privacy:** Requests and tool inputs are sent only over HTTPS between your AI client and Visitt (`https://mcp.visitt.io/mcp` and `https://app.visitt.io`). The plugin package stores no personal data locally.

---

## Support & Legal

- **Website:** [https://www.visitt.io](https://www.visitt.io)
- **Privacy Policy:** [https://www.visitt.io/privacy-policy](https://www.visitt.io/privacy-policy)
- **Terms of Service:** [https://www.visitt.io/terms](https://www.visitt.io/terms)
- **Support:** [support@visitt.io](mailto:support@visitt.io)
- **License:** [MIT](./LICENSE)
