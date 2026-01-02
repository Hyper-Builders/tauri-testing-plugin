# Tauri Verification Workflow

Complete workflow for verifying Tauri v2 applications.

## Pre-Verification Checklist

- [ ] Tauri app builds successfully (`pnpm tauri build`)
- [ ] `tauri-plugin-mcp-bridge` is installed and configured
- [ ] WebSocket port 9223 is available
- [ ] `.hyper/resources/screenshots/` directory exists

## Verification Stages

### Stage 1: Application Launch

1. Launch the Tauri application bundle
2. Wait for WebSocket connection (port 9223)
3. Capture initial screenshot: `step-001-initial.png`

### Stage 2: UI State Verification

1. Verify initial UI state
2. Check for expected elements
3. Capture screenshot: `step-002-ui-state.png`

### Stage 3: Interaction Testing

1. Test primary user flows
2. Click buttons, fill forms, navigate
3. Capture screenshots at key states

### Stage 4: Data Verification

1. Verify data displays correctly
2. Check computed values
3. Validate state persistence

### Stage 5: Error Handling

1. Test error scenarios
2. Verify error messages display
3. Capture error state screenshots

## Screenshot Organization

```
.hyper/resources/screenshots/
├── step-001-initial.png
├── step-002-ui-state.png
├── step-003-interaction.png
├── step-004-data.png
└── step-005-error.png
```

## Reporting Results

Update the task MDX file with:

```markdown
## Verification Results

| Step | Description | Status |
|------|-------------|--------|
| 1 | Application launch | PASS |
| 2 | UI state | PASS |
| 3 | Interactions | PASS |
| 4 | Data verification | PASS |
| 5 | Error handling | PASS |

Screenshots: `.hyper/resources/screenshots/`
```
