# iOS Setup Script

## Pre-requisite Installation

First, create a Brewfile that includes:

```Brewfile
tap "getsentry/xcodebuildmcp"
brew "getsentry/xcodebuildmcp/xcodebuildmcp"
brew "mise"
```

## AI Setup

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
[mcp_servers.apple-docs]
command = "pnpm"
args = ["dlx", "apple-doc-mcp-server@latest"]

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

You can run `! xcodebuildmcp setup` yourself. The options are simple:

- Don't enable debug mode
- Disable Sentry telemetry
- The target platform is iOS
- Workflows to enable: coverage, debugging, device, project-discovery, simulator,
  simulator-management, swift-package, ui-automation, utilities, xcode-ide
- Don't show additional workflows
- Select the only project and scheme
- Select iPhone 17 Pro simulator or any Pro device available at the latest iOS version
- If there's a device listed, select it

## API Server Generation

Ask the user for the API server port locally.

Then, add the following OpenAPI generation packages and generate API client code:
- https://github.com/apple/swift-openapi-generator
- https://github.com/apple/swift-openapi-urlsession

## Formatting

Install [lefthook using mise.toml](https://mise-versions.jdx.dev/tools/lefthook).
Add swift-format to lefthook, no auto-fixing. [ref](https://github.com/swiftlang/swift-format)
`xcrun --find swift-format` can help you find the binary. Install the lefthook git hook.

Add a GitHub Actions CI file to run the formatter. Use linux, not macOS.

Create a memory and remember this: after finishing a task, you should run the formatter.

## Code Architecture

Use MVVM; you can avoid view models for static views (MV). Use @Observable framework and
async/await (e.g. for network calls).

Make CLAUDE.md and AGENTS.md files. In CLAUDE.md, write `@AGENTS.md`. Mention:
- Formatting
- Building & running using the MCPs
- API Client generation
- Architecture

Symlink .claude/skills to .agents/skills.

Tell the user to run `/reload-plugins` to reload MCP servers.
