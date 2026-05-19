# Android Setup Script

The user has created an empty activity. First, create a Brewfile that includes:

```Brewfile
cask "zulu"
tap "jbangdev/tap"
brew "jbangdev/tap/jbang"
```

Let's add an `.mcp.json` file:

```json
{
  "mcpServers": {
    "gradle": {
      "command": "jbang",
      "args": [
        "run",
        "--quiet",
        "--fresh",
        "gradle-mcp@rnett"
      ]
    },
    "mobile-mcp": {
      "command": "pnpm",
      "args": ["dlx", "-y", "@mobilenext/mobile-mcp@latest"]
    }
  }
}
```

In `.codex/config.toml`:

```toml
[mcp_servers.gradle]
command = "jbang"
args = ["run", "--quiet", "--fresh", "gradle-mcp@rnett"]

[mcp_servers.mobile-mcp]
command = "pnpm dlx"
args = ["@mobilenext/mobile-mcp@latest"]
```

## API Server Generation

Install the following packages:
- https://github.com/ktorio/ktor

Ask the user for the API server port locally.

Please read https://ktor.io/docs/server-openapi.html to see what else is needed.

## Code Architecture

Use MVVM; you can avoid view models for static views (MV). Use async/await (e.g. for network calls)
from Kotlin coroutines and StateFlow.
