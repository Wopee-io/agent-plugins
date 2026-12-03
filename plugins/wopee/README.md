# Wopee.io plugin

The Wopee.io MCP server and the `wopee-setup` skill for Claude Code and Codex.

- `mcp/claude.json` and `mcp/codex.json` add the remote server `https://mcp.wopee.io/mcp`. The client signs in with OAuth; there is no API key in any config.
- `skills/wopee-setup` guides the sign-in and checks the connection. On request it writes the key the test SDKs and CI need with `npx -y @wopee-io/init@latest --env-only`, to a git-ignored `.env`, never into the chat or a config.

In Claude Code 2.1.275 or later, install it in one step:

```text
/plugin install wopee --marketplace Wopee-io/agent-plugins
```

Other clients and usage: [README](../../README.md).
