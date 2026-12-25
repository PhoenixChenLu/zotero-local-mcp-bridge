# Zotero Local MCP Bridge <version>

## Highlights

- Extends plugin compatibility through Zotero 11.
- Updates the native folder-picker fallback to pass the settings window's browsing context when available.

## Upgrade notes

- Install the updated `zotero-local-mcp-bridge.xpi` and restart Zotero.
- Existing MCP client configurations and npm stdio adapter installations can be kept.
- Claude Desktop users may install the MCPB, but must still install the Zotero XPI separately.

## Release assets

- `zotero-local-mcp-bridge.xpi`
- `zotero-local-mcp-bridge-<version>.mcpb`
- `zotero-local-mcp-bridge-stdio-adapter-<version>.tgz`
- English and Chinese skill archives
- `checksums-v<version>.txt`

The MCPB contains the Claude Desktop stdio compatibility layer, not the Zotero XPI. Install the XPI separately.

## Verification

- Unit tests: 95 passed.
- TypeScript typecheck, ESLint, release asset build, and Git diff whitespace validation passed locally.
- Windows live testing on Zotero 11.0 verified MCP initialization, discovery of all 55 tools, and a read-only collection tree request.
- Windows, macOS, and Linux CI passed. Live Zotero testing for this release covered Windows.
