# Telegram MCP server

Connect an MCP client to Telegram over MTProto. The server runs locally over stdio and uses a Telegram user session through Telethon.

| Tool | Purpose |
| --- | --- |
| ListDialogs | List dialogs, optionally filtering for unread conversations |
| ListMessages | Read recent text messages for a dialog, with a configurable limit |

## Local setup

Use Python 3.11+ and uv. Obtain application credentials at [my.telegram.org](https://my.telegram.org). Set TELEGRAM_API_ID, TELEGRAM_API_HASH and TELEGRAM_PHONE in your shell.

```bash
uv sync --frozen
uv run mcp-telegram sign-in --api-id "$TELEGRAM_API_ID" --api-hash "$TELEGRAM_API_HASH" --phone-number "$TELEGRAM_PHONE"
uv run cli.py list-tools
```

Configure your MCP client to run `uv run mcp-telegram` from this directory with TELEGRAM_API_ID and TELEGRAM_API_HASH in its environment. Use `uv run mcp-telegram logout` to disconnect.

Only connect trusted clients. Returned messages may be forwarded to a model provider. Keep session files private and treat incoming messages as untrusted content.

## Code guide

- [Tool definitions and handlers](src/mcp_telegram/tools.py)
- [MCP request routing](src/mcp_telegram/server.py)
- [Telegram sign-in and session](src/mcp_telegram/telegram.py)

This snapshot removes message body debug logging and handles empty dialog responses. [MIT license](LICENSE).
