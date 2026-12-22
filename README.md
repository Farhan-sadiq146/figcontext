# figcontext

**Let your AI coding agent read and edit an open Figma file — no Dev Mode MCP, no usage limits, no seat count.**

figcontext is a Figma plugin plus a tiny local WebSocket bridge. Start the
bridge, open the plugin in Figma Desktop, and any agent that can speak MCP
(opencode, Claude Code, Cursor, or your own script) can inspect the document
and write back into it.

[![Figma](https://img.shields.io/badge/Figma-Desktop-informational)](https://www.figma.com/)
[![MCP](https://img.shields.io/badge/MCP-local%20server-success)](https://modelcontextprotocol.io)
[![Node](https://img.shields.io/badge/Node-%3E%3D18-brightgreen)](https://nodejs.org)

---

## Why

Figma's own Dev Mode MCP server is capped per month and per seat, and it only
works in Dev Mode on paid seats. figcontext is a plain plugin talking to
`ws://localhost:3055`, so:

- **no usage limits** — it is a local socket, not an API
- **no paid seat required** — any Figma Desktop account that can load a dev plugin
- **no codes or channels** — the plugin auto-connects to the running bridge
- **works with any agent** — it is a standard MCP server, not tied to one tool

## What the agent can do

| Capability | Detail |
|---|---|
| Read the tree | pages, frames, groups, components, instances, text nodes |
| Inspect nodes | fills, strokes, effects, layout, constraints, typography, variables |
| Understand styles | paints, text styles, effect styles, local variables and collections |
| Write back | create frames, text, shapes, components; move and restyle existing nodes |
| Export | render nodes to PNG/SVG for the agent to look at |

## Install

**1. Node.js 18+** — get LTS from [nodejs.org](https://nodejs.org) if you do not have it.

**2. Install the bridge**

```bash
cd "oc mcp"
npm install
cd bridge && npm install
```

**3. Start the bridge**

```bash
"oc mcp/start-bridge.bat"        # Windows: stays open, logs [bridge] listening ws://localhost:3055
```

or, for a hidden background start on Windows:

```
"oc mcp/bridge/ensure-bridge.vbs"
```

**4. Load the plugin in Figma**

In Figma Desktop, with any file open:

```
Plugins → Development → Import plugin from manifest…   → pick oc mcp/manifest.json
Plugins → Development → oc mcp
```

It connects on its own and stays connected while its window is open.

**5. Point your agent at it**

Copy `oc mcp/opencode.example.json` to `oc mcp/opencode.json` and fix the
absolute path, or register the server yourself:

```json
{
  "mcp": {
    "figma-bridge": {
      "type": "local",
      "command": ["node", "/ABSOLUTE/PATH/TO/oc mcp/bridge/server.js"],
      "enabled": true
    }
  }
}
```

## Repository layout

```
oc mcp/
├─ manifest.json          # Figma plugin manifest (ws://localhost:3055 only)
├─ code.ts / code.js      # plugin main thread - code.js is prebuilt so a clone loads instantly
├─ ui.html                # plugin UI
├─ bridge/
│  ├─ server.js           # MCP + WebSocket bridge (Node, no build step)
│  └─ ensure-bridge.vbs   # hidden background launcher
├─ skill/
│  └─ figma-bridge/       # SKILL.md + tool reference, so an agent knows the arg shapes
├─ context.md             # Figma Plugin API background notes
├─ AGENTS.md              # orientation for an AI editing this repo
└─ start-bridge.bat       # one-click bridge
```

## Requirements and limits

- **Figma Desktop** — development plugins do not load in the browser build.
- **Plugin window must stay open** while an agent is connected.
- `manifest.json` allows exactly `ws://localhost:3055`. Changing the port means
  editing the manifest and re-importing the plugin.
- The bridge relays whatever the open file contains. It is local-only and does
  not phone home, but treat a connected agent as having full access to that
  document.

## Docs

- `oc mcp/README.md` — setup walkthrough in full
- `oc mcp/GUIDE.md` — day-to-day usage
- `oc mcp/skill/figma-bridge/SKILL.md` — the agent-facing contract and tool arguments
- `oc mcp/context.md` — Figma Plugin API reference notes

## License

MIT — see [LICENSE](oc%20mcp/LICENSE).
