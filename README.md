# Dreamirror for Codex

Codex can connect to the remote Dreamirror MCP server through the Dreamirror plugin package or through a manual `config.toml` entry. No local server process is needed.

## Plugin installation (recommended)

This directory is a Codex plugin package with an OpenAI/Codex API-key connection. It contains:

```text
.codex-plugin/plugin.json
mcp.json
.agents/plugins/marketplace.json
assets/icon.png
skills/dreamirror-media/SKILL.md
```

Codex `0.178.0-alpha.5` expects the `.codex-plugin/plugin.json` entry point; a root `plugin.json` is intentionally not present because that version rejects it when both manifests exist.

The plugin uses Codex's native `bearer_token_env_var` setting and reads the key from `DREAMIRROR_API_KEY`. The key is not in the package.

GitHub marketplace install (Codex CLI):

```powershell
$env:DREAMIRROR_API_KEY = "vm_site_your_key"
codex plugin marketplace add icoolfa/dreamirror-codex-plugin
codex plugin add dreamirror@dreamirror
```

For local development, replace `icoolfa/dreamirror-codex-plugin` with the absolute path to this `codex` directory.

The marketplace is named `dreamirror` and exposes one plugin named `dreamirror`. Set `DREAMIRROR_API_KEY` in the environment that launches Codex before you start a session. Codex CLI 0.178 reports `auth_status: bearer_token` for this setup.

For a public marketplace, publish this directory to a public repository and point Codex at the repository marketplace.

## Manual config fallback

1. Create a Dreamirror site API key at `https://dreamirror.tv/#/api-key`. Site keys can use all enabled image and video models; no per-model authorization is required.
2. Set the key in your environment as `DREAMIRROR_API_KEY` (do not commit it):

   ```powershell
   $env:DREAMIRROR_API_KEY = "vm_site_your_key"
   ```

3. Add this to `~/.codex/config.toml` (or a trusted project's `.codex/config.toml`):

   ```toml
   [mcp_servers.dreamirror]
   url = "https://dreamirror.tv/api/mcp"
   bearer_token_env_var = "DREAMIRROR_API_KEY"
   ```

4. Restart Codex and start a new conversation. The Dreamirror tools should appear.

For local Dreamirror development use `url = "http://127.0.0.1:3001/api/mcp"` and a local API key.

## Notes

- The plugin package is portable Agent Plugins 1.1 with OpenAI API-key auth. Public directory acceptance depends on OpenAI's current submission rules and is not guaranteed by local installation.
- `dreamirror_list_models` returns models available to the site key. Old model-specific keys still need their models authorized.
- Tool names are exposed by Codex under the Dreamirror MCP server namespace; use the exact names shown in the client.
- This connector exposes media generation, task polling/cancellation, model listing, and balance only.
