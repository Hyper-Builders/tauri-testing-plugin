# Tauri Testing Troubleshooting

Common issues and solutions when testing Tauri applications.

## WebSocket Connection Issues

### Connection Refused (port 9223)

**Symptoms:**
- "Connection refused" error
- MCP server cannot connect

**Solutions:**
1. Verify `tauri-plugin-mcp-bridge` is in Cargo.toml:
   ```toml
   [dependencies]
   tauri-plugin-mcp-bridge = "0.1"
   ```

2. Verify plugin is registered in src-tauri/src/lib.rs:
   ```rust
   .plugin(tauri_plugin_mcp_bridge::init())
   ```

3. Check no other process is using port 9223:
   ```bash
   lsof -i :9223
   ```

### Connection Drops

**Symptoms:**
- WebSocket disconnects during testing
- Intermittent failures

**Solutions:**
1. Add connection retry logic
2. Check for app crashes in Tauri logs
3. Increase timeout values

## Screenshot Issues

### Screenshot Returns Empty

**Symptoms:**
- Screenshot file is 0 bytes
- No image data captured

**Solutions:**
1. Ensure window is visible and focused
2. Wait for UI to fully render
3. Check file path permissions

### Screenshot Wrong Content

**Symptoms:**
- Screenshot shows wrong window
- Overlay or menu captured instead

**Solutions:**
1. Use `windowId` parameter to target specific window
2. Close overlays before capture
3. Wait for animations to complete

## Element Interaction Issues

### Element Not Found

**Symptoms:**
- Selector returns no elements
- Click/type operations fail

**Solutions:**
1. Verify selector syntax
2. Wait for element to appear
3. Check if element is in shadow DOM

### Click Not Registering

**Symptoms:**
- Element clicked but no action
- Event handlers not firing

**Solutions:**
1. Ensure element is visible and enabled
2. Check for overlapping elements
3. Try clicking center of element

## Build Issues

### Bridge Plugin Build Fails

**Symptoms:**
- Cargo build errors
- Missing dependencies

**Solutions:**
1. Update Rust toolchain
2. Clear Cargo cache: `cargo clean`
3. Verify Tauri v2 compatibility

## Debugging Tips

1. **Enable Verbose Logging:**
   ```bash
   RUST_LOG=debug pnpm tauri dev
   ```

2. **Check DevTools Console:**
   Right-click in app → Inspect → Console

3. **Monitor WebSocket Traffic:**
   Use browser DevTools Network tab with ws:// filter
