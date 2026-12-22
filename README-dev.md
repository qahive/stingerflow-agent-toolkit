# stingerflow-agent-toolkit

Cross-agent plugin toolkit for **Stingerflow** test management, QA workflows, skills, and MCP integrations.

Designed to work from a single repository across **Antigravity**, **Claude Code**, and **GitHub Copilot** (CLI & VS Code).

## Repository Structure

```text
stingerflow-agent-toolkit/
├── .antigravity-plugin/
│   └── plugin.json           # Antigravity native plugin manifest
├── .claude-plugin/
│   ├── plugin.json           # Claude Code plugin manifest
│   └── marketplace.json      # Claude Code marketplace catalog
├── .github/
│   └── plugin/
│       └── marketplace.json  # GitHub Copilot marketplace catalog
├── plugin.json               # Root Agent Plugins manifest (Copilot / VS Code / Antigravity)
├── mcp_config.json           # MCP server config for Antigravity
├── .mcp.json                 # MCP server config for Claude Code & GitHub Copilot
├── mcp/                      # Local MCP server code or helper scripts (optional)
└── skills/                   # Shared Agent Skills (portable across all 3 platforms)
    └── stingerflow-qa/
        └── SKILL.md
```

### Platform Compatibility Matrix

| Component               | Antigravity                                               | Claude Code                       | GitHub Copilot                    |
| :---------------------- | :-------------------------------------------------------- | :-------------------------------- | :-------------------------------- |
| **Plugin manifest**     | `.antigravity-plugin/plugin.json` (or root `plugin.json`) | `.claude-plugin/plugin.json`      | Root `plugin.json`                |
| **Marketplace catalog** | —                                                         | `.claude-plugin/marketplace.json` | `.github/plugin/marketplace.json` |
| **Skills (shared)**     | `skills/<name>/SKILL.md`                                  | `skills/<name>/SKILL.md`          | `skills/<name>/SKILL.md`          |
| **MCP servers**         | `mcp_config.json`                                         | `.mcp.json`                       | `.mcp.json`                       |

## Installation

### Antigravity

Install into your global Antigravity plugins directory (or symlink for local development):

```bash
# Symlink for local development
ln -s "$(pwd)" ~/.gemini/config/plugins/stingerflow-agent-toolkit
```

Install the local plugin folder into your profile

```bash
agy plugin install ../stingerflow-agent-toolkit
```

Enable plugin via Antigravity App UI

1. In the left sidebar, click Plugins (labeled Customizations in earlier versions).
2. Switch to the Installed tab.
3. Find Stingerflow Agent Toolkit (stingerflow-agent-toolkit) and click it (or its ⋮ menu).
4. Enter your STINGERFLOW_API_TOKEN in the variable/credential field (you can generate one at https://www.stingerflow.com/workspace/mcp-integration).
5. Toggle the plugin On / Enabled.

#### Validate plugin.json, MCP servers, hooks, and component discovery

agy plugin validate .antigravity-plugin

### Claude Code

Install directly from GitHub via the marketplace catalog:

```bash
/plugin marketplace add qahive/stingerflow-agent-toolkit
/plugin install stingerflow-agent-toolkit@qahive-stingerflow
```

For local testing:

```bash
claude --plugin-dir .
```

### GitHub Copilot (CLI & VS Code)

Install from GitHub via Copilot CLI:

```bash
copilot plugin marketplace add qahive/stingerflow-agent-toolkit
copilot plugin install stingerflow-agent-toolkit@qahive-stingerflow
```

For local testing:

```bash
copilot plugin install .
```

## Authoring Guidelines

### Adding a Skill

Create a directory under `skills/<skill-name>/SKILL.md` with standard YAML frontmatter:

```markdown
---
name: my-skill
description: Clear trigger description explaining when the agent should load this skill.
---

# Instructions

...
```

All three platforms auto-discover `skills/*/SKILL.md` from the shared `skills/` folder.

### Authentication (`STINGERFLOW_API_TOKEN`)

Generate a StingerFlow Personal Access Token at [stingerflow.com/workspace/mcp-integration](https://www.stingerflow.com/workspace/mcp-integration):

- **Antigravity**: Prompts for `STINGERFLOW_API_TOKEN` automatically in the plugin settings UI via `variables` in `mcp_config.json`.
- **Claude Code & GitHub Copilot**: Export the token in your shell environment so `.mcp.json` interpolates `${STINGERFLOW_API_TOKEN}`:

```bash
export STINGERFLOW_API_TOKEN="your-token-here"
```

### Configuring MCP Servers

Keep `mcp_config.json` (Antigravity) and `.mcp.json` (Claude Code & Copilot) in sync whenever you add or update an MCP server:

- Prefix server names with `stingerflow-` (e.g., `stingerflow-mcp`) to avoid global name collisions.
- For **Streamable HTTP** servers, set `"url": "https://..."`.
- For **Stdio** servers bundled inside `mcp/`, use portable paths (e.g., `${CLAUDE_PLUGIN_ROOT}/mcp/...` in `.mcp.json`).

## Release

Using Ai prompt

```bash
create release on github with zip ./skills/using-stingerflow-mcp folder as attached files:
- using-stingerflow-mcp.zip
```
