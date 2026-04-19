# Getting Started

This page gets you from installation to your first successful ScriptMCP workflow as quickly as possible. It covers the fastest setup path, your first reusable script, your first parameterized script, and the main actions you can take once scripts are stored.

## What This Covers

- Installing ScriptMCP
- Registering it with your AI client
- Creating and using your first script
- Creating and using your first parameterized script
- Understanding the basic script lifecycle actions

## Why It Matters

ScriptMCP is most useful once you understand that scripts are not one-off code snippets. They are compiled, stored, reusable tools that your agent can call again later, inspect, update, export, schedule, and move across databases.

## Goal

By the end of this page, you should be able to:

- install ScriptMCP
- register it with your AI client
- create a reusable script
- run it again through natural language
- understand where to go next for deeper features

## Prerequisites

- A supported AI client such as Claude Code, Codex, or GitHub Copilot with MCP support
- A local ScriptMCP binary installed through the release installer or release package

## Steps

### 1. Install ScriptMCP

Use the installer script for the fastest path.

**Windows (PowerShell):**

```powershell
powershell -c "irm https://sithiro.github.io/ScriptMCP/install.ps1 | iex"
```

**Linux/macOS:**

```bash
curl -fsSL https://sithiro.github.io/ScriptMCP/install.sh | bash
```

The installer downloads the latest release for your platform, extracts it, and prints the binary path you should register with your client.

### 2. Register it with your AI client

After installing, register the ScriptMCP binary path with your client:

```bash
claude mcp add -s user -t stdio scriptmcp -- /path/to/scriptmcp
codex mcp add scriptmcp -- /path/to/scriptmcp
code --add-mcp '{"name":"scriptmcp","command":"/path/to/scriptmcp","args":[]}'
```

For client-specific setup details, see [[Installation and Registration]].

### 3. Create your first script

Ask your AI agent:

```text
Create a script called hello_world that prints Hello, World!
```

The agent should create a script equivalent to:

```csharp
Console.Write("Hello, world!");
```

Now use it naturally:

```text
You:    say hello to the world
Agent:  Hello, world!
```

### 4. Create your first parameterized script

Ask your AI agent:

```text
Create a script called greet that takes a name parameter and prints a greeting
```

The resulting script might look like:

```csharp
Console.Write($"Hello, {name}! Welcome to ScriptMCP.");
```

Now the agent can infer the argument from your request:

```text
You:    say hello to Alice
Agent:  Hello, Alice! Welcome to ScriptMCP.
```

### 5. Understand the basic actions

Once scripts exist in the database, the agent can manage them through the main script lifecycle tools.

| Action | Tool | Description |
| ------ | ---- | ----------- |
| Create | `create_script` | Compile and store a new script |
| List | `list_scripts` | Show stored scripts |
| Inspect | `inspect_script` | View metadata, parameters, and optionally source |
| Call | `call_script` | Execute in-process |
| Call in subprocess | `call_process` | Execute out-of-process |
| Update | `update_script` | Modify one stored field |
| Delete | `delete_script` | Remove a stored script |
| Export | `export_script` | Write source to a local file |
| Load | `load_script` | Load source from a local file |
| Compile | `compile_script` | Recompile and export a DLL |

## Expected Result

After these steps, ScriptMCP should be installed, registered, and able to store reusable scripts that the agent can call again later through normal language requests.

## Variations

- If you prefer editor-first authoring, use [[Import and Export]] after your first working script.
- If you want recurring automation, continue to [[Scheduling]].
- If you want scripts to write output somewhere other than chat, continue to [[Terminal and Token-Free Output]] or [[Telegram Notifications]].

## Common Pitfalls

- Treating script creation like a one-time code generation step. The main value comes from reuse.
- Forgetting that scripts persist in a database and survive restarts.
- Using only simple scripts and missing import/export, scheduling, databases, and output routing.

## Related Pages

- [[Installation and Registration]]
- [[First Scripts]]
- [[Script Lifecycle]]
- [[Script Types]]

## Next Steps

- Read [[First Scripts]] for a more deliberate set of early script examples.
- Read [[Script Lifecycle]] to understand how scripts are stored, inspected, updated, exported, and reused.
- Read [[Installation and Registration]] if you need client-specific setup detail.
