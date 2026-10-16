# Quickstart

Try the MCP server with Claude Desktop on a fresh, local Gramps Web — about 5 minutes.

*Tested with: gramps-web-mcp-rs 1.6, Gramps Web 26.10.0, Claude Desktop 2.42304.0, October 2026.*

**You need:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) (running) and [Claude Desktop](https://claude.ai/download) (macOS or Windows).

Already have Gramps Web? Skip this page and [choose a setup](https://github.com/Alexey-N-Chernyshov/gramps-web-mcp-rs/blob/main/docs/choose-setup.md) instead.

---

## 1. Start Gramps Web

In an empty folder:

```bash
curl -O https://raw.githubusercontent.com/Alexey-N-Chernyshov/gramps-web-mcp-rs/main/examples/quickstart/docker-compose.yml
docker compose up -d
docker pull ghcr.io/alexey-n-chernyshov/gramps-web-mcp-rs:latest
```

Open <http://localhost:5000> and log in with `gramps-mcp` / `gramps-mcp`. The tree is empty — that's expected.

## 2. Connect Claude Desktop

In Claude Desktop open **Settings → Developer → Edit Config** and put this into `claude_desktop_config.json` (merge with `mcpServers` if the file already has it):

```json
{
  "mcpServers": {
    "gramps-quickstart": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i", "--network", "gramps-quickstart_default",
        "-e", "GRAMPS_API_URL=http://grampsweb:5000",
        "-e", "GRAMPS_USERNAME=gramps-mcp",
        "-e", "GRAMPS_PASSWORD=gramps-mcp",
        "ghcr.io/alexey-n-chernyshov/gramps-web-mcp-rs:latest"
      ]
    }
  }
}
```

Quit Claude Desktop completely and start it again. `gramps-quickstart` should appear in the tools menu.

<img width="799" height="290" alt="Screenshot 2026-10-16 at 19 04 45" src="https://github.com/user-attachments/assets/7f0de47e-d730-41e4-bef5-74df1bc05a60" />

## 3. Ask Claude

Turn on web search in the chat, then try:

> Create Marie Curie in my Gramps tree using Wikipedia: birth and death dates and places, and a short biographical note. Add her husband and daughters with their dates and places, link them as a family, and cite Wikipedia as the source for each fact. Show me a summary at the end.

Claude asks for permission before each tool call the first time — allow the `gramps-quickstart` tools.

<img width="789" height="144" alt="Screenshot 2026-10-16 at 19 06 16" src="https://github.com/user-attachments/assets/7ad7fc7f-e67d-42ae-9776-d76020450ce2" />

LLMs make mistakes: check dates, places and links before treating the result as final.

## 4. Check the result

Open <http://localhost:5000> → **People** → Marie Curie: events with dates and places, the note, the family with Irène and Ève, and a citation on each fact.

<img width="1023" height="827" alt="Screenshot 2026-10-16 at 19 20 53" src="https://github.com/user-attachments/assets/a29e45e5-4aba-4bdb-82d6-402870eae5cc" />

## 5. Clean up

When you're done:

In claude_desktop_config.json, remove the gramps-quickstart entry and restart Claude Desktop.
In the quickstart folder, stop Gramps Web and delete its data:

```bash
   docker compose down -v
```

(docker compose down without -v stops it but keeps the tree for next time.) 3. Optionally remove the downloaded images:

```bash
   docker rmi ghcr.io/alexey-n-chernyshov/gramps-web-mcp-rs:latest ghcr.io/gramps-project/grampsweb:26.10.0 valkey/valkey:8-alpine
```

## Next

- Keep using it: [choose a setup](https://github.com/Alexey-N-Chernyshov/gramps-web-mcp-rs/blob/main/docs/choose-setup.md) for your real tree.
- Other clients: [Clients](Clients).
- Stop: `docker compose down` (data is kept). Delete everything: `docker compose down -v`.
