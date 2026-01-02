# Tauri Testing Plugin

Tauri v2 application testing with MCP bridge.

## Components

- **1 Skill**: `tauri-testing` - Verification workflow guidance
- **1 MCP Server**: `tauri-testing` - Screenshot capture and DOM interaction

## Skill: tauri-testing

Provides workflow guidance for:
- Application launch and verification
- Screenshot capture organization
- Interactive testing (click, type, get text)
- Troubleshooting common issues

## MCP Server: tauri-testing

Uses `tauri-mcp-server` via npx to provide:
- Screenshot capture to `.hyper/resources/screenshots/`
- DOM interaction capabilities
- WebSocket communication with Tauri apps

## Configuration

The MCP server is configured with:
```json
{
  "command": "npx",
  "args": ["-y", "tauri-mcp-server@latest"],
  "env": {
    "TAURI_MCP_SCREENSHOT_DIR": ".hyper/resources/screenshots"
  }
}
```
