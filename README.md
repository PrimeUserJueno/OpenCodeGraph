# OpenCodeGraph

OpenCodeGraph builds a fast, 100% local SQLite code graph from any source tree and exposes it to AI coding agents as an MCP server over `stdio`.

## Why use OpenCodeGraph

- **Cut token usage and coding mistakes:** Instead of reading full files or grepping repeatedly to trace how modules connect, coding agents query exact symbol definitions, callers, callees, and change impact in a single call.
- **100% local and private:** Uses deterministic source parsing and Node's built-in SQLite (`WAL` + `FTS5`). No cloud database, no subscription, no external API calls, and no code leaving your machine.
- **Clean repo footprint:** Initializing with `--local-only` stores the index in `.codegraph/` and ignores itself so your target repo's `git status` stays clean.

## Requirements

- **Node.js 22.12 through 24.x** (uses Node's built-in `node:sqlite`)

## Quickstart

Clone, install dependencies, and build:

```sh
git clone https://github.com/PrimeUserJueno/OpenCodeGraph.git
cd OpenCodeGraph
export CODEGRAPH_TELEMETRY=0 DO_NOT_TRACK=1 CODEGRAPH_NO_DAEMON=1
npm ci
npm run build
```

*(If you already have locked dependencies cached locally, you can use `npm ci --offline`.)*

Index any local repository you want agents to query:

```sh
node dist/bin/codegraph.js init --yes --local-only /absolute/path/to/your-repo
```

To check index health or refresh after edits:

```sh
node dist/bin/codegraph.js status /absolute/path/to/your-repo
node dist/bin/codegraph.js index /absolute/path/to/your-repo
```

## Connect to your MCP client

Replace `/absolute/path/to/OpenCodeGraph` with the path where you cloned this repo. All examples below run over `stdio` with telemetry, daemon, and background file watching disabled, and expose the 8 read-only graph tools.

### Cursor / Grok Build (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "opencodegraph": {
      "command": "node",
      "args": [
        "/absolute/path/to/OpenCodeGraph/dist/bin/codegraph.js",
        "serve",
        "--mcp",
        "--no-watch"
      ],
      "env": {
        "CODEGRAPH_TELEMETRY": "0",
        "DO_NOT_TRACK": "1",
        "CODEGRAPH_NO_DAEMON": "1",
        "CODEGRAPH_MCP_TOOLS": "explore,search,callers,callees,impact,node,status,files"
      }
    }
  }
}
```

### Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.opencodegraph]
command = "node"
args = [
  "/absolute/path/to/OpenCodeGraph/dist/bin/codegraph.js",
  "serve",
  "--mcp",
  "--no-watch"
]

[mcp_servers.opencodegraph.env]
CODEGRAPH_TELEMETRY = "0"
DO_NOT_TRACK = "1"
CODEGRAPH_NO_DAEMON = "1"
CODEGRAPH_MCP_TOOLS = "explore,search,callers,callees,impact,node,status,files"
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "opencodegraph": {
      "command": "node",
      "args": [
        "/absolute/path/to/OpenCodeGraph/dist/bin/codegraph.js",
        "serve",
        "--mcp",
        "--no-watch"
      ],
      "env": {
        "CODEGRAPH_TELEMETRY": "0",
        "DO_NOT_TRACK": "1",
        "CODEGRAPH_NO_DAEMON": "1",
        "CODEGRAPH_MCP_TOOLS": "explore,search,callers,callees,impact,node,status,files"
      }
    }
  }
}
```

*(Optional: append `"--path", "/absolute/path/to/your-repo"` to `args` if you want a default project path instead of passing `projectPath` per tool call.)*

## MCP tools

| Tool | Use |
| --- | --- |
| `codegraph_explore` | Gather graph context, verbatim source, and call paths for a symbol or area in one call. |
| `codegraph_search` | Find symbols by name or partial name. |
| `codegraph_callers` | List functions or methods that call a symbol. |
| `codegraph_callees` | List functions or methods that a symbol calls. |
| `codegraph_impact` | Inspect downstream dependencies affected by changing a symbol. |
| `codegraph_node` | Read a specific symbol's definition/trail or read an indexed file with its dependents. |
| `codegraph_status` | Check index health (file, node, and edge counts and pending changes). |
| `codegraph_files` | List the indexed file tree with languages and symbol counts. |

## Standalone checks

Run the test suite from the repository root:

```sh
npm test
```

To verify the `stdio` MCP server directly, initialize a small repository with `init --yes --local-only`, launch `serve --mcp --no-watch`, send `initialize`, `notifications/initialized`, and `tools/list`, confirm all 8 `codegraph_*` tools are returned, and close `stdin` to exit cleanly.

## License & attribution

Derived from [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph/tree/6b9839fe13e62d8ea2836f49dbd043b0ef05b398) at commit `6b9839fe`. The upstream MIT license and copyright notice are preserved verbatim in [LICENSE](LICENSE).
