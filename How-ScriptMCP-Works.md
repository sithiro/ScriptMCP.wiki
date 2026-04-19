# How ScriptMCP Works

This page explains the runtime model behind ScriptMCP. It covers how the agent, MCP server, Roslyn compiler, SQLite database, execution modes, and output routing work together.

## What This Covers

- The end-to-end runtime flow
- How code scripts are compiled and stored
- How instructions scripts differ from code scripts
- How execution, persistence, and output delivery fit together

## Why It Matters

If you only think of ScriptMCP as “the thing that creates scripts,” you miss most of the product. The core value is that scripts become reusable agent tools: compiled, stored, callable later, chainable, schedulable, and routable to multiple output targets.

## How It Works

```text
AI Agent ──► MCP Protocol ──► ScriptMCP Server ──► .NET 9 ──► Execute ──┐
   ▲                                │                                   │
   │                                ▼                                   │
   │  Token-consume           Roslyn Compiler                           │
   └────────────────┐               │                                   │
Terminal            │               ▼                                   │
Window              │         SQLite Database                           │
Tabs       Token    │      (scripts + assemblies)                       │
File       -free    │                                                   │
Telegram ◄───────── └─────── Output ◄───────────────────────────────────┘
```

The runtime flow is:

1. The agent receives a natural-language request.
2. The agent chooses a ScriptMCP tool such as `create_script`, `inspect_script`, `call_script`, `call_process`, or a database or scheduling tool.
3. For `code` scripts, ScriptMCP compiles the supplied C# source with Roslyn.
4. ScriptMCP stores the script metadata, source, and compiled assembly in the active SQLite database.
5. The agent can later inspect, update, export, import, schedule, or execute that stored script.
6. Output can go back to the agent or be directed elsewhere to reduce token usage.

## Key Concepts

### ScriptMCP is database-backed

Scripts are not ephemeral chat artifacts. They persist in a local SQLite database and survive server restarts. This persistence is what makes them reusable tools rather than one-time generated code.

### ScriptMCP supports two script types

- `code` scripts are compiled C# and executed by the runtime
- `instructions` scripts are plain-English workflows the agent follows

### Execution has multiple modes

- `call_script` runs a script in-process
- `call_process` runs it out-of-process
- `ScriptMCP.Proc()` allows script-driven subprocess concurrency

### Output is part of the design

ScriptMCP does not assume all output should return to the chat. It can direct output to:

- the agent
- terminal windows
- terminal tabs
- files
- Telegram

This matters because large outputs do not always need to be consumed by the model.

### The active database matters

Script creation, lookup, scheduling, export/import workflows, and script availability all depend on the currently active database. ScriptMCP supports switching databases at runtime without restarting the server.

## Examples

### Example: create and reuse a code script

```text
You:    create a script that returns exactly the current time
Agent:  Script 'get_time' created successfully.

You:    what time is it?
Agent:  10:07:39 pm
```

What happened:

1. The agent called `create_script`.
2. ScriptMCP compiled the C# code and stored it in SQLite.
3. On the second request, the agent reused the stored script instead of generating new code.

### Example: token-free output delivery

```text
You:    show me my watchlist in a new window
Agent:  (opens a terminal window and returns no table data to the agent)
```

What happened:

1. The agent selected `call_process`.
2. ScriptMCP executed the script in a subprocess.
3. Output was directed to a terminal target instead of being returned through chat.

## Common Pitfalls

- Treating ScriptMCP like a one-shot code generator instead of a persistent script runtime
- Forgetting that output routing is a first-class feature, not just a convenience
- Ignoring the active database and then wondering why scripts are missing
- Assuming `instructions` scripts behave like compiled code scripts

## Related Pages

- [[Script Lifecycle]]
- [[Script Types]]
- [[Database Management]]
- [[Terminal and Token-Free Output]]

## Next Steps

- Read [[Script Lifecycle]] to understand how scripts move through create, inspect, update, export, and reuse flows.
- Read [[Script Types]] to understand the difference between `code` and `instructions` scripts.
- Read [[Database Management]] if you want to understand how persistence and multi-database workflows fit in.
