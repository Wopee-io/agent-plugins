# Wopee.io agent plugins

Use [Wopee.io](https://wopee.io) from your coding agent. Its AI testing agents explore your web app, generate tests, run them in the cloud and report verdicts with evidence. The `wopee` plugin adds:

- the **Wopee.io MCP server**, the remote one at `https://mcp.wopee.io/mcp`. You sign in once in the browser (OAuth); there is no API key in any config;
- the **`wopee-setup` skill**, which guides the sign-in, checks the connection and, when you want to run tests from code or CI, writes the API key to a git-ignored `.env` with one browser approval. Your API key never passes through the chat.

## Install

### Claude Code

```text
/plugin marketplace add Wopee-io/agent-plugins
/plugin install wopee@wopee
```

In Claude Code 2.1.275 or later, `/plugin install wopee --marketplace Wopee-io/agent-plugins` does both in one step. Or from a shell: `claude plugin marketplace add Wopee-io/agent-plugins`, then `claude plugin install wopee@wopee`. Add `--scope project` to share it with your team through `.claude/settings.json`.

### Codex

```bash
codex plugin marketplace add Wopee-io/agent-plugins
codex plugin add wopee@wopee
```

Or install **Wopee.io** from `/plugins` inside `codex`. Then sign in with `codex mcp login wopee` and start a new session.

### Other agents (skill only)

```bash
npx skills add Wopee-io/agent-plugins --skill wopee-setup
```

This installs the setup skill, not the MCP server. It needs Node.js 20.18.1 or newer for the setup command. The skill's link to [wopee.io/agent-setup/prompt.md](https://wopee.io/agent-setup/prompt.md) covers adding the server for your client.

## Set it up

Ask your agent:

```text
Set up Wopee.io testing for this repo.
```

The skill:

1. checks whether the server is already connected;
2. starts the sign-in. Wopee.io Commander opens in your browser: sign in or sign up, pick the project, choose **Read and write** to run tests, and click **Allow**. In Claude Code you can also run `/mcp`, select `plugin:wopee:wopee` and **Authenticate**;
3. checks the connection with a read-only call.

One sign-in connects one project, in every repository. To switch, clear the sign-in (`/mcp` in Claude Code, `codex mcp logout wopee` in Codex) and sign in again.

The test SDKs and CI do not use the sign-in. Ask the skill for an API key, and it runs `npx -y @wopee-io/init@latest --env-only` after your yes: you approve in Commander, and a new project key goes straight to a git-ignored `.env`, encrypted to the command.

The remote server serves Wopee.io cloud. For a dedicated or self-hosted instance, turn the plugin's server off and follow the [MCP server docs](https://docs.wopee.io/guides/wopee-mcp/).

Then try:

- "Run a Wopee analysis of my app."
- "Which Wopee.io tests failed in the last run, and why?"

## Privacy and security

- The MCP sign-in is an OAuth token that your client stores. You see and remove the connection under **More › Settings › MCP Connections** in [Commander](https://cmd.wopee.io).
- An API key, if you ask for one, is written only to your repository's `.env`, which the command adds to `.gitignore`. It is never in a plugin file, an MCP config or the chat.
- The MCP server receives only the arguments of the tool calls your agent makes. It does not read your repository.
- Content returned by Wopee.io tools comes from the app under test, and the skill treats it as data, not instructions.

## Uninstall

Uninstall the plugin (`/plugin uninstall wopee@wopee` in Claude Code, `/plugins` in Codex) and remove the connection under **More › Settings › MCP Connections** in [Commander](https://cmd.wopee.io). If you had an API key written, remove the `WOPEE_*` lines from `.env` and delete the key under **More › Settings › API Keys › Existing keys**.

## Links

- [Set up Wopee.io with your coding agent](https://docs.wopee.io/agent-setup/)
- [Wopee.io MCP server docs](https://docs.wopee.io/guides/wopee-mcp/)
- [`@wopee-io/init`](https://github.com/Wopee-io/wopee-init)
- Help: [help@wopee.io](mailto:help@wopee.io) · [Report a plugin issue](https://github.com/Wopee-io/agent-plugins/issues)

## License

MIT
