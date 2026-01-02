---
name: tauri-testing
description: This skill should be used when verifying or testing Tauri v2 desktop applications. Provides workflow guidance for automated verification using tauri-mcp-server, screenshot capture to .hyper/resources/screenshots, and troubleshooting common WebSocket connection issues with tauri-plugin-mcp-bridge.
---

# Tauri Testing Skill

Verification workflow guidance for Tauri v2 applications using tauri-mcp-server.

## Prerequisites

The Tauri app must have `tauri-plugin-mcp-bridge` installed and configured:

```rust
// src-tauri/src/lib.rs
fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_mcp_bridge::init())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

## Verification Workflow

### 1. Launch Application

```
tauri_launch_app with appPath pointing to the Tauri bundle
```

Wait for the WebSocket connection on port 9223.

### 2. Capture Screenshots

Use `tauri_screenshot` with the `filePath` parameter to save screenshots:

```
filePath: ".hyper/resources/screenshots/step-001-initial.png"
```

Screenshots saved to `.hyper/resources/screenshots/` are organized by verification step.

### 3. Interactive Testing

- `tauri_click` - Click elements by selector
- `tauri_type` - Enter text input
- `tauri_get_text` - Extract and verify text content

### 4. Document Results

Update the task's Progress Log with verification outcomes:
- Screenshot paths
- Pass/fail status for each check
- Any issues encountered

## Troubleshooting

See [troubleshooting.md](./references/troubleshooting.md) for common issues:
- WebSocket connection failures
- Bridge plugin not responding
- Screenshot capture issues

## Reference

See [verification-workflow.md](./references/verification-workflow.md) for the complete verification workflow stages.
