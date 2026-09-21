# SendPulse Cursor Plugin

Official SendPulse Plugin for [Cursor](https://cursor.com) that empowers AI agents with SendPulse email, CRM, chatbot, SMTP, and course automation.

## Installation & Setup

To configure SendPulse MCP server in Cursor, you need to install SendPulse Plugin, which contains MCP server settings.

### Installation via Cursor's agent chat:

To install the plugin, enter the command in Cursor's agent chat:

```
/add-plugin sendpulse
```

### Installation from the Cursor Marketplace:

1. Open **Cursor → Customize**.
2. Navigate to **Plugins**
3. Click **Browse Marketplace**.
4. Search for **"SendPulse"**.
5. Click **Add to Cursor**.

<details>
<summary>Manual setup</summary>

1. Open **Cursor → Settings → Tools & MCP**.
2. Click **New MCP Server**.
3. Enter the following configuration and save:

```json
{
  "mcpServers": {
    "sendpulse": {
      "url": "https://mcp.sendpulse.com/mcp"
    }
  }
}
```

</details>

## Resources

* [SendPulse Website](https://sendpulse.com)
* [SendPulse MCP](https://sendpulse.com/features/mcp)
* [SendPulse REST API Documentation](https://sendpulse.com/integrations/api)
