# Android Setup Script

The user has created an empty activity. First, create a Brewfile that includes:

```Brewfile
cask "zulu"
tap "jbangdev/tap"
brew "jbangdev/tap/jbang"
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

Use MVVM for complex apps like heavy business logic. For the most part, you can avoid view models
for most views (MV). Use async/await (e.g. for network calls) from Kotlin coroutines and StateFlow.

Make CLAUDE.md and AGENTS.md files. In CLAUDE.md, write `@AGENTS.md`. Mention:
- Formatting
- Building & running using the MCPs
- API Client generation
- Architecture

Symlink .claude/skills to .agents/skills.

Tell the user to run `/reload-plugins` to reload MCP servers.

---

With lefthook (via mise.toml config), add https://github.com/ktlint/ktlint for linting
and formatting in pre-commit. Only run checks in pre-commit, don't auto-fix.

---

Ask the user if they have an accompanying website; if they do:

Remember this: when implementing the app, use Claude in Chrome to check what the website looks
like. Then, use the gradle mcp to build and mobile-mcp/mobilecli to navigate on the Android device.
If they have an OpenAPI spec, then use ktor client and KotlinX serialization, and handwrite the models
and API class operations. Check if https://github.com/fabrikt-io/fabrikt uses a parser that supports 3.1.
As of August 2026, they still use an outdated 3.0 parser. If they use a new parser, let the user know.
Otherwise, handwrite the API.

In our repository .claude settings file, we should add a hook: https://code.claude.com/docs/en/hooks-guide PostToolUse "Edit|Write|Update" for any of these, make sure Claude Code
"command": "echo 'Reminder: always test with mobile-mcp and claude in chrome to make sure the website and app look the same when the full feature is complete so you don't have to do it
for every write to a file. Navigate, interact and screenshot for comparison

Also, add it for TaskCompleted.

Also, on TaskCompleted you should also Remind claude to auto compact if a full feature is complete and tested with navigation, interactivity, and screenshotted.
