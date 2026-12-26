# OpenCodeGraph

OpenCodeGraph builds a local SQLite code graph from a source tree and exposes
it to MCP clients over stdio. It uses deterministic source parsing. The index
lives in the target repository's `.codegraph/` directory.

Derived from [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph/tree/6b9839fe13e62d8ea2836f49dbd043b0ef05b398)
at commit `6b9839fe`. The upstream MIT license and copyright notice are in
[LICENSE](LICENSE).

## Local quickstart

Use Node.js 22.12 through 24.x and a small repository you have permission to
index. The following workflow uses no cloud service or model and disables
telemetry, the daemon, and the file watcher.

From the OpenCodeGraph source directory, build with installed dependencies.
If you have already cached the locked dependencies, `npm ci --offline` can
install them without registry access.

```sh
export CODEGRAPH_TELEMETRY=0 DO_NOT_TRACK=1 CODEGRAPH_NO_DAEMON=1
npm run build
node dist/bin/codegraph.js init --yes --local-only /absolute/path/to/repo
```

Configure your MCP client to launch the following command over stdio. Pass the
same environment variables through to the server, plus the tool allowlist.

```sh
export CODEGRAPH_MCP_TOOLS=explore,search,callers,callees,impact,node,status,files
node /absolute/path/to/opencodegraph/dist/bin/codegraph.js serve --mcp --no-watch --path /absolute/path/to/repo
```

| Tool | Use |
| --- | --- |
| `codegraph_explore` | Gather graph context and source for a symbol or area. |
| `codegraph_search` | Find symbols by name. |
| `codegraph_callers` | Find callers of a symbol. |
| `codegraph_callees` | Find the symbols it calls. |
| `codegraph_impact` | Inspect dependencies that may be affected by a change. |
| `codegraph_node` | Inspect a symbol and its location. |
| `codegraph_status` | Check the state of the local index. |
| `codegraph_files` | List indexed files. |

## Standalone checks

Run `npm test` from the source directory with local dependencies installed.
For a small stdio check, initialize a disposable repository using the commands
above. Use an MCP client to send `initialize`, `notifications/initialized`,
and `tools/list`. Verify that the server reports the eight listed tools, then
close its stdin to end the session.
