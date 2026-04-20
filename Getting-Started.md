# Getting Started

This page gets you from installation to your first successful ScriptMCP workflow as quickly as possible. It covers the fastest setup path, your first reusable script, your first parameterized script, and the main actions you can take once scripts are stored.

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
| Search | `search_scripts` | Search stored scripts by source or metadata |
| Export | `export_script` | Write source to a local file |
| Load | `load_script` | Load source from a local file |
| Compile | `compile_script` | Recompile and export a DLL |

### 6. Reuse the script through normal language

The point of ScriptMCP is not just to generate code once. After the script is stored, the agent can reuse it later from ordinary requests instead of generating the same tool again.

```text
You:    say hello to Bob
Agent:  Hello, Bob! Welcome to ScriptMCP.
```

That reuse step is what turns ScriptMCP into a persistent toolbelt rather than a one-shot code generator.

### 7. Know where to go next

At this point you have already covered installation, registration, first use, and reuse. The next pages depend on what you want to do next:

- Go to [[First Scripts]] if you want a cleaner set of early examples, including instructions scripts and import/export.
- Go to [[Script Lifecycle]] if you want to understand inspect, update, delete, export, load, compile, and search in a fuller lifecycle view.
- Go to [[Script Types]] if you want to understand when to choose `code` vs `instructions`.
- Go to [[Installation and Registration]] if you need more client-specific setup detail.
- Go to [[Scheduling]] or [[Terminal and Token-Free Output]] if you want recurring automation or non-chat output.



