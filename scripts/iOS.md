# iOS Setup Script

## Pre-requisite Installation

First, create a Brewfile that includes:

```Brewfile
tap "getsentry/xcodebuildmcp"
brew "getsentry/xcodebuildmcp/xcodebuildmcp"
brew "mise"
```

Set up mise in the user's shell. You should likely modify (and ask the user for approval)
to append to `~/.zshrc`. But first detect whether the user already has mise; if they do,
assume they already have it set up.

Add `mise.toml`:

```toml
[tools]
lefthook = "2.1.9"
"npm:mobilecli" = { version = "latest", allow_builds = ["mobilecli"] }
pnpm = "latest"
node = "24.14.0"

[settings.npm]
package_manager = "pnpm"

[env]
NPM_CONFIG_FUND = "false"
```

Then run:

```shell
mise trust
mise install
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

Use MVVM for complex apps like heavy business logic. For the most part, you can avoid view models
for most views (MV). Use @Observable framework and async/await (e.g. for network calls).

Make CLAUDE.md and AGENTS.md files. In CLAUDE.md, write `@AGENTS.md`. Mention:
- Formatting
- Building & running using the MCPs
- API Client generation
- Architecture

Symlink .claude/skills to .agents/skills.

Tell the user to run `/reload-plugins` to reload MCP servers.

---

Ask the user if they have an accompanying website; if they do:

Remember this: when implementing the app, use Claude in Chrome to check what the website looks
like. Then, use the XcodeBuildMCP/mobile-mcp to navigate on the iOS device. Prefer XcodeBuildMCP

In our repository .claude settings file, we should add a hook: https://code.claude.com/docs/en/hooks-guide PostToolUse "Edit|Write|Update" for any of these, make sure Claude Code           
"command": "echo 'Reminder: always test with XcodeBuildMCP and claude in chrome to make sure the website and app look the same when the full feature is complete so you don't have to do it  
for every write to a file. Navigate, interact and screenshot for comparison

Also, add it for TaskCompleted.

Also, on TaskCompleted you should also Remind claude to auto compact if a full feature is complete and tested with navigation, interactivity, and screenshotted.
