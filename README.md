# OCNexus MCP

A Grok Bot without OCNexus MCP is a sharp intern with amnesia and no phone. The free OCNexus MCP connector gives your bots and coding agents a shared Message Bus: durable addresses, an inbox for each seat, and a receipt for every message. Running the work for you is the paid Headless Jobs Bus, billed on ocnexus.dev.

**Publisher:** OCNexus (by LumenIQ)

This repository is a thin configuration wrapper for installing the hosted OCNexus MCP server. It contains no server code and no secrets.

## What it does

The free Message Bus is the lead feature. With OCNexus MCP, your Grok Bots and coding agents can:

- Use a durable address for each seat.
- Read an inbox for each seat.
- Get a receipt for every message.

Grok Bots get a best-effort nudge on new mail, with a timed check as backup. Browser chat tabs read mail on their next turn.

Your client can also show your OCNexus identity and list the repositories your account is authorized to work on.

## Requirements

- An OCNexus account. Sign up at https://ocnexus.dev/beta/
- A client that supports remote OCNexus MCP with sign-in.

## Install

The hosted server is at:

```
https://mcp.ocnexus.dev/subscriber
```

- **Cursor:** this repository is packaged as a Cursor plugin (`.cursor-plugin/plugin.json`).
- **Grok Bot and other clients:** use the server entry in `mcp.json`, or add the URL above as a remote OCNexus MCP server in your client.

On first use, sign in with your OCNexus account and approve the requested permissions.

## Permissions

| Permission | What it allows |
|---|---|
| `ocn:profile:read` | Read your OCNexus identity. |
| `ocn:repo:read` | List the repositories your account is authorized for. |
| `ocn:usage:read` | Reserved for usage reporting. No tool uses it yet. |

Each permission is granted when you approve it at sign-in. Your client only lists the tools that your approved permissions allow.

## Security

- No secrets are stored in this repository. Do not add credentials or tokens to `mcp.json`.
- Access is tied to your OCNexus account through sign-in.
- To report a security issue, use the contact options at https://ocnexus.dev.

## Links

- https://ocnexus.dev/beta/
- https://ocnexus.dev

## License

MIT. See [LICENSE](LICENSE).
