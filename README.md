<div align="center">

# figcontext

**Give your AI agent eyes and hands inside Figma.**

Read any open Figma file, then write back into it — frames, text, components, variables, prototypes.
Local WebSocket bridge, 157 tools, no Dev Mode, no usage limits, no API key.

<img src="docs/hero.svg" alt="figcontext - an AI agent reading and writing a Figma file through a local bridge" width="100%" />

[![Figma Plugin](https://img.shields.io/badge/Figma-development%20plugin-F24E1E?logo=figma&logoColor=white)](https://www.figma.com)
[![MCP](https://img.shields.io/badge/MCP-model%20context%20protocol-6E56CF)](https://modelcontextprotocol.io)
[![Tools](https://img.shields.io/badge/tools-157-brightgreen)](oc%20mcp/bridge/server.js)
[![Node](https://img.shields.io/badge/node-%E2%89%A518-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![License](https://img.shields.io/badge/license-MIT-blue)](oc%20mcp/LICENSE)
[![Works with](https://img.shields.io/badge/works%20with-opencode%20%C2%B7%20Claude%20Code%20%C2%B7%20Cursor%20%C2%B7%20any%20MCP%20client-black)](#works-with)

[Quick start](#quick-start) · [Why](#why-figcontext) · [What it can do](#what-it-can-do) · [How it works](#how-it-works) · [FAQ](#faq)

</div>

---

## Why figcontext

Figma already has a Dev Mode MCP server. It is also rate limited per seat, paid-seat only, and locked behind Dev Mode. figcontext takes the other road: a normal Figma development plugin talking to `ws://localhost:3055`, wrapped in a standard MCP server.

|  | figcontext | Figma Dev Mode MCP |
|---|---|---|
| Usage limits | **none** — it is a local socket | capped per month |
| Seat requirement | any account that can load a dev plugin | paid Dev/Full seat |
| Needs Dev Mode on | no | yes |
| Tools exposed | **157** | a small core set |
| Works with | any MCP client | the clients Figma wires up |
| Runs offline | yes, after install | network round trips |

The whole thing is a plugin, a Node bridge, and a socket on localhost. Nothing phones home.

---

## What it can do

157 tools across the document. A sample:

<table>
<tr><td valign="top" width="50%">

**Read**

- `get_document_info` — file, pages, current page
- `get_node_tree` — serialize a subtree to depth 10
- `get_selection` — the selected nodes, ready to code from
- `find_nodes` — query by type, name, property
- `inspect_css` — CSS for a node
- `get_measurements` — spacing and sizes
- `get_local_components` — design system inventory
- `get_local_styles` — paint / text / effect tokens
- `get_local_variables` — variable collections and modes

</td><td valign="top" width="50%">

**Write**

- `create_frame`, `create_text`, `create_rectangle`
- `set_layout` — auto-layout, padding, alignment, grids
- `set_fills`, `set_strokes`, `set_effects`, `set_blend_mode`
- `create_component`, `create_instance`, `swap_instance`
- `create_variable`, `bind_variable_to_property`
- `apply_style`, `set_text_props`, `set_text_range`
- `add_prototype_link`, `set_reactions`
- `export_node` — PNG, JPG, SVG, PDF, MP4, GIF, WEBM

</td></tr>
</table>

Also included: `undo`, `batch_tools`, `watch_document`, `create_slide`, `create_table`, `create_sticky`, `create_code_block`, `set_vector_network`, `outline_stroke`, `rescale_node`, `set_dev_status`, `notify`, version-history snapshots, and font/variable/component-key imports.

Every tool argument shape is documented in [`oc mcp/skill/figma-bridge/references/tools.md`](oc%20mcp/skill/figma-bridge/references/tools.md), and [`SKILL.md`](oc%20mcp/skill/figma-bridge/SKILL.md) teaches an agent when to reach for which.

---

## Quick start

**1 — Node 18+**
Grab LTS from [nodejs.org](https://nodejs.org) if you do not have it.

**2 — install the bridge**

```bash
git clone https://github.com/Farhan-sadiq146/figcontext.git
cd "figcontext/oc mcp"
npm install && cd bridge && npm install
```

**3 — start it**

```bash
start-bridge.bat            # Windows: window stays open, logs [bridge] listening ws://localhost:3055
```

Unix, or any shell:

```bash
node bridge/server.js
```

**4 — load the plugin**

In **Figma Desktop**, with any file open:

```
Plugins → Development → Import plugin from manifest…   → choose "oc mcp/manifest.json"
Plugins → Development → oc mcp
```

It connects by itself. No codes, no channels, nothing to paste.

**5 — point your agent at it**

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

Or copy [`oc mcp/opencode.example.json`](oc%20mcp/opencode.example.json) and fix the path.

Ask it: *"read my current Figma selection and rebuild it as a React component."*

---

## Works with

Any client that speaks MCP over stdio:

`opencode` · `Claude Code` · `Cursor` · `Windsurf` · `Cline` · your own script

The plugin side is plain Figma Plugin API — no agent-specific code.

---

## How it works

```
┌─────────────────┐    stdio / JSON-RPC    ┌──────────────────┐    WebSocket    ┌────────────────┐
│  your AI agent  │ ◄────────────────────► │  bridge/server.js │ ◄─────────────► │  Figma plugin  │
│  (MCP client)   │                        │   localhost:3055  │                 │  open document │
└─────────────────┘                        └──────────────────┘                 └────────────────┘
```

The bridge is both an MCP server and a WebSocket relay. It exposes 157 tools, forwards each call to the open plugin, and returns the serialized node data. The plugin window must stay open while an agent is connected — closing it drops the socket.

Repository layout:

```
oc mcp/
├─ manifest.json        plugin manifest (ws://localhost:3055 only)
├─ code.ts / code.js    plugin main thread — code.js is prebuilt, a clone loads instantly
├─ ui.html              plugin UI
├─ bridge/server.js     MCP + WebSocket bridge, no build step
├─ bridge/ensure-bridge.vbs   hidden background launcher (Windows)
├─ skill/figma-bridge/  SKILL.md + per-tool argument reference
├─ context.md           Figma Plugin API notes
└─ AGENTS.md            orientation for an AI editing this repo
```

---

## FAQ

**Does this need a Figma API token?**
No. There is no Figma REST API call anywhere — the plugin runs inside your file and talks to your own machine.

**Does Figma rate limit it?**
No. Limits apply to Figma's hosted Dev Mode MCP server. This is a socket on localhost.

**Does it work in the browser version of Figma?**
No. Development plugins load only in Figma Desktop.

**Will it work on a Free plan?**
Yes, as long as you can load a development plugin in Figma Desktop.

**Can it break my file?**
It edits live, exactly like you would by hand. There is an `undo` tool and a version-history tool. Work on a branch if you care about the file.

**Where does my design data go?**
Nowhere. Plugin → localhost → your agent. No telemetry, no upload.

**Why is `code.js` committed if it is a build artifact?**
So a fresh clone loads in Figma without running `tsc` first.

---

## Docs

| File | What it covers |
|---|---|
| [`oc mcp/README.md`](oc%20mcp/README.md) | full setup walkthrough |
| [`oc mcp/GUIDE.md`](oc%20mcp/GUIDE.md) | day-to-day usage |
| [`oc mcp/skill/figma-bridge/SKILL.md`](oc%20mcp/skill/figma-bridge/SKILL.md) | the agent-facing contract |
| [`oc mcp/skill/figma-bridge/references/tools.md`](oc%20mcp/skill/figma-bridge/references/tools.md) | every tool and its arguments |
| [`oc mcp/context.md`](oc%20mcp/context.md) | Figma Plugin API background |

---

<div align="center">

MIT licensed · built for [Figma Desktop](https://www.figma.com) + [MCP](https://modelcontextprotocol.io)

If figcontext saves you a Dev Mode seat, star the repo.

</div>
