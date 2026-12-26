# OpenClaw ↔ OpenWork MCP Connectors

> **Experimental.** Both connectors are prototypes. Interfaces, config formats and
> behaviour may change without notice, and nothing here is production-ready or
> officially supported. Test on your own machines, keep backups, and read the code
> before you trust it with an agent that can act on your behalf.

An index for the two MCP connectors that link **OpenClaw** and **OpenWork** in both
directions. Each direction is its own repository with its own setup instructions.

| Repository | Direction | What it gives you |
| --- | --- | --- |
| **[OpenWork_MCP_Connect](https://github.com/svensons001/OpenWork_MCP_Connect)** | OpenClaw → OpenWork | OpenClaw's agent can drive an **OpenWork desktop** instance: read its state and act in it, through the `openwork-ui-mcp` server. |
| **[OpenClaw_MCP_Connect](https://github.com/svensons001/OpenClaw_MCP_Connect)** | OpenWork → OpenClaw | OpenWork's agent (its OpenCode engine) gets **OpenClaw tools**: conversations, messages and events from a gateway, through `openclaw mcp serve`. |

Both are implemented with the [Model Context Protocol](https://modelcontextprotocol.io)
over **SSH stdio**. No port is opened on either side and nothing is exposed to the LAN.

## Why two connectors

The two sides know different things:

* **OpenWork** is the desktop workplace: local files, documents, artifacts, the UI a
  person is actually looking at.
* **OpenClaw** is the always-on agent gateway: long-running sessions, tools, memory,
  channels such as chat apps, and machines it already administers.

Neither can see the other's world. MCP is the common language for tool calls, and SSH
stdio is the simplest transport that needs no firewall changes, no TLS certificate and
no inbound port:

* A direction uses **one SSH key** in **one direction** — the calling host logs into the
  host that runs the server.
* stdio travels inside the SSH channel. Nothing listens on a network interface.
* On the OpenWork side the desktop bridge listens on a **random loopback port** guarded
  by a **bearer token**, and the MCP server reads it from the app's local discovery file.

## How they fit together

```
            OpenClaw → OpenWork                      OpenWork → OpenClaw
  ┌──────────┐   MCP    ┌──────────────┐   ┌────────────────┐   MCP   ┌──────────┐
  │ OpenClaw │ stdio    │ openwork-ui- │   │ OpenWork /     │  stdio  │ openclaw │
  │ gateway  │ ───────► │ mcp  (on the │   │ OpenCode engine│ ──────► │ mcp serve│
  │          │   SSH    │ OpenWork     │   │ (on the        │   SSH   │ (gateway │
  │          │          │ host)        │   │ OpenWork host) │         │  host)   │
  └──────────┘          └──────┬───────┘   └────────────────┘         └──────────┘
                               │ HTTP loopback + bearer token
                        ┌──────▼───────┐
                        │  OpenWork    │
                        │  desktop app │
                        └──────────────┘
```

You can run one direction, the other, or both. Running both turns the pair into a
two-way agent bridge: each agent can call the other's tools.

## Linking them up

Each direction is configured on the **calling** side. Do them independently and verify
one before starting the other.

### 1. OpenClaw → OpenWork — [`OpenWork_MCP_Connect`](https://github.com/svensons001/OpenWork_MCP_Connect)

Requirements: OpenWork desktop **installed and running** on the target host, `node`/`npx`
there, and key-based SSH from the OpenClaw gateway host to that machine.

```bash
openclaw mcp add openwork-ui \
  --command ssh \
  --arg user@openwork-host \
  --arg npx --arg -y --arg openwork-ui-mcp

openclaw mcp doctor openwork-ui --probe
```

### 2. OpenWork → OpenClaw — [`OpenClaw_MCP_Connect`](https://github.com/svensons001/OpenClaw_MCP_Connect)

Requirements: an OpenClaw installation on the gateway host and key-based SSH from the
OpenWork host to that gateway.

Add the server to the OpenCode config OpenWork uses (`~/.config/opencode/opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "openclaw": {
      "type": "local",
      "command": [
        "ssh",
        "-o", "BatchMode=yes",
        "-o", "IdentitiesOnly=yes",
        "-o", "ConnectTimeout=10",
        "-o", "ServerAliveInterval=30",
        "-o", "ServerAliveCountMax=3",
        "-i", "/home/youruser/.ssh/openclaw_tunnel",
        "user@gateway-host",
        "openclaw", "mcp", "serve"
      ]
    }
  }
}
```

The exact snippets live in each repository under `config/`.

## Practical notes

* Use **separate keys per direction** and put them in `~/.ssh` with `600` permissions.
  A key that can log in from your notebook to the gateway is not the key that lets the
  gateway drive your desktop.
* `BatchMode=yes` and `IdentitiesOnly=yes` keep the connection non-interactive, which is
  what an agent needs; `ConnectTimeout` and `ServerAlive*` stop a dead link from hanging
  a turn.
* Restrict the keys on the receiving side (`from=`, and a forced command where possible)
  so a leaked key cannot open a full shell.
* Tools that are exposed are tools that can be called. Start with read-only access, add
  write access deliberately, and keep the agent away from anything you would not let it
  touch unsupervised.
* Nothing here replaces backups.

## License

MIT, © 2026 Sven Hotzkow — see [LICENSE](LICENSE). Each connector repository carries its
own MIT license.
