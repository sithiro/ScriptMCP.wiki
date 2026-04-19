# Installation and Registration

This page explains how to install ScriptMCP and register it with supported AI clients. It is the canonical page for setup, binary registration, and first verification steps.

## Goal

By the end of this page, you should have ScriptMCP installed locally, registered with your chosen client, and ready to answer a first ScriptMCP-backed request.

## Prerequisites

- A supported platform
- An AI client with MCP support
- Permission to install and run a local ScriptMCP binary

## Steps

### 1. Install ScriptMCP

**Windows (PowerShell):**

```powershell
powershell -c "irm https://sithiro.github.io/ScriptMCP/install.ps1 | iex"
```

**Linux/macOS:**

```bash
curl -fsSL https://sithiro.github.io/ScriptMCP/install.sh | bash
```

The installer downloads the latest release for your platform and prints the path to the `scriptmcp` binary.

### 2. Register the binary with your client

```bash
claude mcp add -s user -t stdio scriptmcp -- /path/to/scriptmcp
codex mcp add scriptmcp -- /path/to/scriptmcp
code --add-mcp '{"name":"scriptmcp","command":"/path/to/scriptmcp","args":[]}'
```

### 3. Manual client configuration

If you prefer manual configuration, use the client-specific settings below.

**Claude Desktop**

```json
{
  "mcpServers": {
    "scriptmcp": {
      "command": "path/to/scriptmcp"
    }
  }
}
```

**Claude Code**

```json
{
  "mcpServers": {
    "scriptmcp": {
      "command": "path/to/scriptmcp"
    }
  }
}
```

**GitHub Copilot / VS Code**

```json
{
  "mcp": {
    "servers": {
      "scriptmcp": {
        "command": "path/to/scriptmcp",
        "args": []
      }
    }
  }
}
```

### 4. Verify installation

After registration, ask the agent for a simple action:

```text
Create a script called hello_world that prints Hello, World!
```

If ScriptMCP is registered correctly, the agent should use ScriptMCP tools to create and store the script.

## Expected Result

ScriptMCP should be installed, registered with your client, and reachable by the agent for script creation and execution.

## Common Pitfalls

- Registering the wrong binary path after install
- Forgetting to restart or reload the client after changing MCP configuration
- Assuming registration is the same across all clients; the exact command shape varies

## Related Pages

- [[Getting Started]]
- [[First Scripts]]
- [[CLI Reference]]

## Next Steps

- Continue to [[Getting Started]] for the shortest path to first success.
- Continue to [[First Scripts]] if you want more structured first-use examples.
