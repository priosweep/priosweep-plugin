# Priosweep plugin

Read Priosweep priorities, explain updates and prepare a current security briefing. Read-only.

One package for Cursor, Grok Bot, Claude Code and Codex / ChatGPT. It connects
to the Priosweep MCP server at https://priosweep.app/mcp. Sign in with OAuth when your client asks
and grant only read permissions on the consent screen. The package contains no
token or secret.

## Skills

- `priosweep-priorities`: Use Priosweep results to identify what to fix first in a chosen application or environment. Use for prioritization requests, not for applying dependency upgrades.
- `priosweep-explain-update`: Explain why a particular Priosweep update or finding is prioritized, using its recorded evidence and application context. Use for explanations, not for applying a fix or general security advice without Priosweep results.
- `priosweep-security-briefing`: Prepare a current security briefing from Priosweep priorities and scan coverage for a chosen organization/application scope. Use for team security summaries, not for sending a report or inventing weekly trends.

## Install

### Cursor and Grok Bot

The plugin is not in the Cursor Marketplace or any public directory yet. Both
clients read `.cursor-plugin/plugin.json`.

- Cursor: clone this repository into the local plugin folder (no symlink), then
  reload the window.

  ```sh
  git clone https://github.com/priosweep/priosweep-plugin ~/.cursor/plugins/local/priosweep
  ```

- Grok Bot: add https://github.com/priosweep/priosweep-plugin where your setup lets you add
  plugins.

### Claude Code

```sh
claude plugin marketplace add priosweep/priosweep-plugin
claude plugin install priosweep@priosweep
```

### Codex

```sh
git clone https://github.com/priosweep/priosweep-plugin
codex plugin marketplace add ./priosweep-plugin
codex plugin add priosweep@priosweep
```

The Codex manifest is `.codex-plugin/plugin.json`, with its MCP server in
`.codex-mcp.json`.

### ChatGPT

The plugin is not published in the ChatGPT plugin directory yet. Until then,
connect ChatGPT to the MCP server at https://priosweep.app/mcp as a custom MCP server. This gives
ChatGPT the tools only, with no packaged skills. The listing uses the portable
`plugin.json` and `mcp.json` at the repository root.

## Links

- Website: https://priosweep.ai
- Support: https://priosweep.ai/support
- Privacy policy: https://priosweep.ai/privacy
- Terms of service: https://priosweep.ai/terms

## License

MIT, see [LICENSE](LICENSE).
