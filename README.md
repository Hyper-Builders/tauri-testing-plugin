# Tauri Testing Plugin

A Claude Code plugin for testing Tauri v2 desktop applications. Provides screenshot capture, DOM interaction, and verification workflows via MCP (Model Context Protocol).

## Installation

### 1. Add the Marketplace

```bash
/plugin marketplace add Hyper-Builders/tauri-testing-plugin
```

### 2. Install the Plugin

```bash
/plugin install tauri-testing@tauri-testing-marketplace
```

## Requirements

Your Tauri app needs the MCP bridge plugin installed for Claude Code to interact with it.

### Add to Cargo.toml

```toml
[dependencies]
tauri-mcp = { git = "https://github.com/p3gleg/tauri-plugin-mcp" }
```

### Register in lib.rs

```rust
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_mcp::init_with_config(
            tauri_mcp::PluginConfig::new("YourAppName".to_string())
                .start_socket_server(true)
        ))
        // ... other plugins
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

## Features

### MCP Server

The plugin includes the `tauri-testing` MCP server that provides:

- `tauri_launch_app` - Launch Tauri application
- `tauri_screenshot` - Capture screenshots
- `tauri_click` - Click elements by selector
- `tauri_type` - Enter text input
- `tauri_get_text` - Extract text content

Screenshots are saved to `.hyper/resources/screenshots/` by default.

### Skill

The `tauri-testing` skill provides guidance for:

- Verification workflow stages
- Screenshot organization
- Troubleshooting common issues
- Best practices for Tauri app testing

## Usage

Once installed, the skill activates when you ask about testing Tauri apps:

```
"Help me verify the settings page in my Tauri app"
"Take a screenshot of the main window"
"Test the login flow in Hyper Control"
```

## Related Projects

- [mcp-server-tauri](https://github.com/Hyper-Builders/mcp-server-tauri) - The MCP server this plugin uses
- [hyper-engineering](https://github.com/juanbermudez/hyper-eng) - Spec-driven development plugin (works great alongside this)

## License

MIT
