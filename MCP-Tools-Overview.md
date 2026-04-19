# MCP Tools Overview

ScriptMCP exposes 21 MCP tools grouped by purpose. This page is the high-level entry point to the tool reference and helps you choose which reference page to read next.

## Overview

The tools fall into four main groups:

- script management
- execution
- database management
- scheduling

These reference pages describe the exact tool contracts. For when and why to use them, the feature pages remain the better starting point.

## Commands or Tools

### Script management tools

Use these to create, inspect, update, delete, import, export, compile, and list scripts.

Reference page:

- [[Script Management Tools]]

### Execution tools

Use these to run scripts in-process or out-of-process and control output routing.

Reference page:

- [[Execution Tools]]

### Database tools

Use these to inspect, switch, delete, and search within the active database.

Reference page:

- [[Database Tools]]

### Scheduling tools

Use these to create and manage recurring execution.

Reference page:

- [[Scheduling Tools]]

## Behavior Notes

- ScriptMCP is database-backed, so most tool behavior depends on the active database.
- `code` scripts compile before storage; failed compilation blocks persistence.
- `call_process` is the main entry point for subprocess execution, token-free terminal output, file output modes, and Telegram delivery.
- Scheduling is OS-backed and behaves differently on Windows vs Linux/macOS.

## Examples

### Example: create then run

```text
You:    create a script called hello_world that prints Hello, World!
Agent:  Script 'hello_world' created successfully.

You:    say hello to the world
Agent:  Hello, world!
```

### Example: run in a new tab instead of chat

```text
You:    show me my tech watchlist in a new tab
Agent:  (calls `call_process` with terminal output mode)
```

### Example: schedule a recurring task

```text
You:    schedule get_btc_price every 5 minutes
Agent:  Scheduled task created and started.
```

## Related Pages

- [[Script Management Tools]]
- [[Execution Tools]]
- [[Database Tools]]
- [[Scheduling Tools]]

## Next Steps

- Read [[Script Management Tools]] if you want the full script lifecycle reference.
- Read [[Execution Tools]] if you are focused on `call_script` and `call_process`.
- Read [[Database Tools]] or [[Scheduling Tools]] for database and automation operations.
