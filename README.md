![Visitt](./assets/logo.svg)

# Visitt MCP

Official [Visitt](https://www.visitt.io) Model Context Protocol (MCP) server for connecting AI assistants to your commercial real estate operations — scoped strictly to your signed-in Visitt permissions.

- **Remote MCP Server URL:** `https://mcp.visitt.io/mcp`
- **Authentication:** OAuth 2.0

---

## Quick Setup

### Claude & Claude Code

- **Claude.ai / Claude Desktop:** Install from the [Claude Directory](https://claude.ai/directory/visitt), or add `https://mcp.visitt.io/mcp` under **Settings → Connectors** and sign in with your Visitt account.
- **Claude Code:** Install from the [Claude Directory](https://claude.ai/directory/visitt) or load this repository directly, then run `/mcp` to sign in.

### ChatGPT & Codex

- **ChatGPT / Codex Directory:** Install from [Visitt on ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b10100d7f448191ac718ac46138a593), or add `https://mcp.visitt.io/mcp` under **Plugins → Add custom MCP server**.

### Microsoft 365 Copilot

- **Microsoft 365 / Teams Connector:** TBD. Contact [support@visitt.io](mailto:support@visitt.io) for onboarding assistance.

### Grok

- **Grok Marketplace:** TBD.
- **Direct install:**

```bash
grok plugin install https://github.com/visittio/visitt-mcp --trust
```

Or add `https://mcp.visitt.io/mcp` as an HTTP MCP server.

### Cursor

- **Cursor Marketplace:** TBD.
- **One-click install:** [Install Visitt MCP in Cursor](https://cursor.com/en/install-mcp?name=visitt&config=eyJ1cmwiOiJodHRwczovL21jcC52aXNpdHQuaW8vbWNwIn0%3D)
- **Deeplink:**

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=visitt&config=eyJ1cmwiOiJodHRwczovL21jcC52aXNpdHQuaW8vbWNwIn0%3D
```

### GitHub Copilot & VS Code

- **One-click install:** [Install Visitt MCP in VS Code](https://vscode.dev/redirect/mcp/install?name=visitt&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.visitt.io%2Fmcp%22%7D)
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

## What You Can Do

- **Properties, Buildings & Spaces** — Browse properties, buildings, floors, suites, common areas, and equipment.
- **Work Orders** — Search, inspect activity history, and aggregate work orders by property, status, priority, category, or assignee.
- **Inspections & Preventive Maintenance** — Review schedules, open/completed/missed occurrences, checklists, and completion metrics.
- **Tenants & Contacts** — Look up tenants, leased spaces, and tenant contacts.
- **Documents & COIs** — Track property, tenant, and vendor documents, certificates of insurance, and upcoming expirations.
- **Team Directory** — Look up staff members and their property assignments.

---

## Example Prompts

- *"Summarize all open high-priority work orders created in the last 7 days grouped by property."*
- *"Which properties had missed preventive maintenance inspections last month?"*
- *"Find all documents and COIs expiring in the next 30 days across our downtown buildings."*
- *"Show the activity timeline on work order #10482."*

---

## Security & Permissions

- **OAuth 2.0 Sign-In:** This repository contains no secrets or executable code. Connecting opens Visitt's OAuth 2.0 consent flow (including SSO where configured).
- **Scoped to Your Role:** Every request runs under your signed-in Visitt user's properties, feature flags, and role permissions.
- **Data Privacy:** Requests travel over HTTPS directly between your AI client and Visitt (`https://mcp.visitt.io/mcp`). No data is stored locally.

---

## Support & Legal

- **Website:** [https://www.visitt.io](https://www.visitt.io)
- **Privacy Policy:** [https://www.visitt.io/privacy-policy](https://www.visitt.io/privacy-policy)
- **Terms of Service:** [https://www.visitt.io/terms](https://www.visitt.io/terms)
- **Support:** [support@visitt.io](mailto:support@visitt.io)
- **License:** [MIT](./LICENSE)
