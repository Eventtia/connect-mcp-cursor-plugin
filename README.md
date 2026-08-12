# Eventtia

Cursor plugin that connects agents to [Eventtia](https://www.eventtia.com) through Eventtia's official remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

Create and manage events, attendees and attendee types, workshops, sessions and speakers, payments, custom fields, and check-ins in the signed-in Eventtia account.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **Eventtia**.
3. Click **Install**, then complete the Eventtia sign-in prompt.

Or run `/add-plugin eventtia` in chat.

## MCP

```json
{
  "mcpServers": {
    "eventtia": {
      "type": "http",
      "url": "https://connect-mcp.eventtia.com/mcp"
    }
  }
}
```

Auth is OAuth 2.1 (authorization code + PKCE) against Eventtia. Cursor prompts for Eventtia sign-in when the plugin connects — there is no API key to configure. The server supports dynamic client registration, and tool calls run against the account that authorizes the connection.

## Before you connect

You need an Eventtia account on [connect.eventtia.com](https://connect.eventtia.com) with API access enabled. Tool calls operate on the events and data that account can already reach — the plugin does not grant additional permissions.

## What it exposes

One tool per operation in the Eventtia Connect API V4, covering:

- **Events** — search, read, create and update events; event modules, summaries and custom fields.
- **Attendees** — list and search by name or email, read, create, update, confirm, reject, and resend emails.
- **Attendee types** — types, custom fields, form schemas, and group limits.
- **Workshops & sessions** — read and manage workshops and sessions, enroll and unenroll attendees, workshop stats.
- **Speakers** — read, create and update.
- **Payments** — list, create and delete.
- **Check-ins** — checkpoints plus event, workshop and checkpoint check-in records.

## Notes

- Write operations (create, update, delete) act on live Eventtia data. Tools are annotated so Cursor can distinguish read-only from destructive calls, but review before confirming.
- MCP tool inputs and outputs may change as the API evolves. For a stable contract, use the [Eventtia Connect API V4](https://docs-connect-api-v4.eventtia.com/reference) directly.

## License

MIT
