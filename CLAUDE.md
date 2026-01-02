# Tauri Testing Plugin Marketplace

This repository is a Claude Code plugin marketplace that distributes the `tauri-testing` plugin for testing Tauri v2 applications.

## Repository Structure

```
tauri-testing-plugin/
├── .claude-plugin/
│   └── marketplace.json     # Marketplace catalog
├── plugins/
│   └── tauri-testing/       # The actual plugin
│       ├── .claude-plugin/
│       │   └── plugin.json  # Plugin metadata
│       ├── skills/          # 1 skill
│       │   └── tauri-testing/
│       └── README.md
├── README.md                # User documentation
└── CLAUDE.md                # This file
```

## Marketplace.json Structure

```json
{
  "name": "tauri-testing-marketplace",
  "owner": { ... },
  "metadata": { ... },
  "plugins": [
    {
      "name": "tauri-testing",
      "description": "...",
      "version": "1.0.0",
      "source": "./plugins/tauri-testing"
    }
  ]
}
```

## Version Management

When updating the plugin:

1. Update `plugins/tauri-testing/.claude-plugin/plugin.json` version
2. Update `.claude-plugin/marketplace.json` plugin version
3. Update descriptions if component counts change

## Testing

```bash
# Add marketplace locally
/plugin marketplace add ./tauri-testing-plugin

# Install plugin
/plugin install tauri-testing@tauri-testing-marketplace
```
