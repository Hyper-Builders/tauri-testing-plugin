# Tauri Testing Plugin Development

A Claude Code plugin for Tauri v2 application testing.

## Plugin Structure

```
plugins/tauri-testing/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest
├── skills/
│   └── tauri-testing/
│       ├── SKILL.md         # Skill definition
│       └── references/
│           ├── verification-workflow.md
│           └── troubleshooting.md
├── CLAUDE.md                # This file
└── README.md                # User documentation
```

## Component Counts

Current: **1 skill, 1 MCP server**

## MCP Server

The plugin uses `tauri-mcp-server` via npx. This server communicates with Tauri apps that have the MCP bridge plugin installed.

## Version Updates

When making changes:

1. Update version in `plugin.json`
2. Update version in `../../.claude-plugin/marketplace.json`
3. Update README if component counts change

## Testing Locally

```bash
claude --plugin-dir ./plugins/tauri-testing
```
