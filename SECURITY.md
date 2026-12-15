# Security Policy

## Scope

`dealportrait/skills` contains pure Markdown `SKILL.md` instructions, reference playbooks, and static plugin manifests (`plugin.json`, `.claude-plugin/marketplace.json`, `.cursor-plugin/plugin.json`).

- No runtime executables, compiled binaries, or obfuscated scripts are distributed in this repository.
- No telemetry or remote prompt fetching is performed by any skill file.
- Standalone mode runs entirely inside the user's local agent workspace without external network credentials.
- Optional live publishing uses the official hosted DealPortrait MCP server (`https://mcp.dealportrait.com/mcp`) over HTTPS with OAuth 2.1 + PKCE (`S256`) or explicitly user-supplied scoped Bearer keys.

## Reporting a Vulnerability

Please report security issues or suspicious skill behavior privately to **hello@dealportrait.com**. We acknowledge reports within one business day.
