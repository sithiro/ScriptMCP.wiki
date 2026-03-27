# Getting Started

## Installation

### Single-Command Install

Use the installer script if you want the fastest setup path:

**Windows (PowerShell):**
```powershell
powershell -c "irm https://sithiro.github.io/ScriptMCP/install.ps1 | iex"
```

**macOS / Linux:**
```bash
curl -fsSL https://sithiro.github.io/ScriptMCP/install.sh | bash
```

The installer downloads the latest release for your platform, extracts it into a versioned folder, and prints the binary path you can drop into your MCP client config.

### From GitHub Releases

Download the latest release for your platform from the [Releases page](https://github.com/sithiro/ScriptMCP/releases):

- `scriptmcp-win-x64.zip` — Windows x64
- `scriptmcp-linux-x64.tar.gz` — Linux x64
- `scriptmcp-osx-arm64.tar.gz` — macOS Apple Silicon

ScriptMCP is self-contained — no .NET SDK required on the target machine.

### Register With Your AI Client

After installing ScriptMCP, register it with your agent using the printed binary path:

```bash
claude mcp add -s user -t stdio scriptmcp -- /path/to/scriptmcp
codex mcp add scriptmcp -- /path/to/scriptmcp
code --add-mcp '{"name":"scriptmcp","command":"/path/to/scriptmcp","args":[]}'
```

- `claude mcp add ...` registers ScriptMCP for Claude Code.
- `codex mcp add ...` registers ScriptMCP for Codex.
- `code --add-mcp ...` registers ScriptMCP for GitHub Copilot in VS Code.

If you prefer manual configuration, use the client-specific settings below.

**Claude Desktop** (`claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "scriptmcp": {
      "command": "path/to/scriptmcp"
    }
  }
}
```

**Claude Code** (`.mcp.json` in project root):
```json
{
  "mcpServers": {
    "scriptmcp": {
      "command": "path/to/scriptmcp"
    }
  }
}
```

## Your First Script

Ask your AI agent:

> "Create a script called hello_world that prints Hello, World!"

Behind the scenes, the agent calls `create_script`:

```csharp
Console.Write("Hello, World!");
```

Then calls `call_script` to run it:

```
Hello, World!
```

The script is now stored in the database. You can call it again anytime.

## Your First Parameterized Script

> "Create a script called greet that takes a name parameter and prints a greeting"

```csharp
Console.Write($"Hello, {name}! Welcome to ScriptMCP.");
```

Call it with arguments:
```json
{"name": "Alice"}
```

Output:
```
Hello, Alice! Welcome to ScriptMCP.
```

Parameters are auto-parsed from JSON and exposed as typed variables in your code.

## Script Lifecycle

```
create_script  ──►  inspect_script  ──►  call_script
     │                                        │
     ▼                                        ▼
update_script                            call_process
     │                                   (subprocess)
     ▼
delete_script
```

| Action | Tool | Description |
|--------|------|-------------|
| Create | `create_script` | Compile and store a new script |
| List | `list_scripts` | See all available scripts |
| Inspect | `inspect_script` | View metadata, parameters, source |
| Call | `call_script` | Execute in-process |
| Call (parallel) | `call_process` | Execute as subprocess |
| Update | `update_script` | Modify one field |
| Delete | `delete_script` | Remove from database |
| Export | `export_script` | Save source to a local file |
| Load | `load_script` | Import source from a local file |
| Compile | `compile_script` | Recompile and export assembly to DLL |

## Next Steps

- [[Script Types]] — Understand code vs instructions scripts
- [[Scripting Environment]] — What's available in your scripts
- [[Cookbook]] — Common patterns and recipes
