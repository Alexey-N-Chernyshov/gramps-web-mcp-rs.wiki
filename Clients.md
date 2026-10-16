# Clients

How to connect an MCP client to gramps-web-mcp-rs. Set up the server first — the [setup guides](https://github.com/Alexey-N-Chernyshov/gramps-web-mcp-rs/blob/main/docs/choose-setup.md) end with either a **launch command** (stdio) or a **URL + auth** (HTTP).

*Tested with: gramps-web-mcp-rs 1.6, Claude Desktop 2.42304.0, October 2026.*

| Client | stdio (local) | HTTP on LAN/VPN | HTTPS on the internet | Auth over HTTP |
| --- | --- | --- | --- | --- |
| Claude Desktop — local config | ✅ | — | — | — |
| Custom connector (claude.ai, Claude Desktop, mobile) | — | ❌ connects from Anthropic's cloud | ✅ port 443 | OAuth or static token header |
| Claude Code | ✅ | ✅ | ✅ | OAuth or static token header |

## Claude Desktop — local config (stdio)

**Settings → Developer → Edit Config**, add your launch command to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "gramps-web": {
      "command": "docker",
      "args": ["run", "--rm", "-i",
               "-e", "GRAMPS_API_URL=https://gramps.example.com",
               "-e", "GRAMPS_USERNAME=…", "-e", "GRAMPS_PASSWORD=…",
               "ghcr.io/alexey-n-chernyshov/gramps-web-mcp-rs:latest"]
    }
  }
}
```

Restart Claude Desktop completely. Working example: [Quickstart](Quickstart).

## Custom connector (claude.ai, Claude Desktop, mobile)

The connection is made from Anthropic's cloud, not from your device, so the server must be reachable from the public internet over HTTPS ([Anthropic help](https://support.claude.com/en/articles/11175166-about-custom-connectors-using-remote-mcp)). Use the standard port 443 — a non-standard port didn't work in testing. Connectors belong to your Claude account, not to one app.

**Customize → Connectors → + Add → Add custom connector**, URL: `https://gramps-mcp.example.com/mcp`. (Team/Enterprise: an owner adds it under **Organization settings → Connectors**, members then click **Connect**.)

- **OAuth** (`MCP_OAUTH_ENABLED=true`): nothing else to fill in. On connect, a login form opens — sign in with your own Gramps Web account.
- **Static token**: under **Request headers** add `Authorization` with value `Bearer <MCP_AUTH_TOKEN>`.

<!-- screenshot: connector settings -->

## Claude Code

stdio:

```bash
claude mcp add gramps-web -- docker run --rm -i \
  -e GRAMPS_API_URL=https://gramps.example.com \
  -e GRAMPS_USERNAME=… -e GRAMPS_PASSWORD=… \
  ghcr.io/alexey-n-chernyshov/gramps-web-mcp-rs:latest
```

HTTP with a static token:

```bash
claude mcp add --transport http gramps-web https://gramps-mcp.example.com/mcp \
  --header "Authorization: Bearer <MCP_AUTH_TOKEN>"
```

HTTP with OAuth: add without `--header`, then run `/mcp` in Claude Code, select the server and finish the login in the browser (or run `claude mcp login gramps-web`).

By default the server is added for the current project only; use `--scope user` for all projects or `--scope project` to share it via `.mcp.json`.

## Other clients

Any MCP client that supports stdio or Streamable HTTP works. Use the launch command or URL + auth from your setup guide.
