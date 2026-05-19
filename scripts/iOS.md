# Android Setup Script

The user has created an empty activity.

## Pre-requisite Installation

First, create a Brewfile that includes:

```Brewfile
tap "getsentry/xcodebuildmcp"
brew "getsentry/xcodebuildmcp/xcodebuildmcp"
```

Let's add an `.mcp.json` file:

```json
{
  "mcpServers": {
    "apple-docs": {
      "command": "pnpm",
      "args": ["dlx", "apple-doc-mcp-server@latest"]
    },
    "mobile-mcp": {
      "command": "pnpm",
      "args": ["dlx", "-y", "@mobilenext/mobile-mcp@latest"]
    },
    "XcodeBuildMCP": {
      "command": "pnpm",
      "args": ["dlx", "-y", "xcodebuildmcp@latest", "mcp"]
    }
  }
}
```
In `.codex/config.toml`:

```toml
[mcp_servers.mobile-mcp]
command = "pnpm"
args = ["dlx", "@mobilenext/mobile-mcp@latest"]

[mcp_servers.XcodeBuildMCP]
command = "pnpm"
args = ["dlx", "-y", "xcodebuildmcp@latest", "mcp"]
```

Then, run: `xcodebuildmcp setup` and `xcodebuildmcp init`. You may get several prompts; please
confirm selection with the user prior to answering on behalf of the user.

MCP Installation refs:
- https://github.com/MightyDillah/apple-doc-mcp
- https://www.xcodebuildmcp.com/docs/setup

## API Server Generation

Ask the user for the API server port locally.

Then, add the following OpenAPI generation packages:
- https://github.com/apple/swift-openapi-generator
- https://github.com/apple/swift-openapi-urlsession

## Code Architecture

Use MVVM; you can avoid view models for static views (MV). Use @Observable framework and
async/await (e.g. for network calls).
