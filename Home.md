# ScriptMCP Wiki

ScriptMCP is a script runtime and reusable toolbelt for AI agents. It lets an agent create, import, compile, store, update, export, and execute reusable C# scripts on the fly with no restart required. Scripts persist in a local SQLite database, can run in-process or out-of-process, can execute in parallel, can be scheduled for recurring execution, and can deliver output back to the agent or directly to terminal windows, terminal tabs, files, or Telegram.

## What This Covers

This page is the landing page for the ScriptMCP wiki. It gives you the fastest entry points into installation, first-use onboarding, core concepts, features, tool reference, recipes, and troubleshooting.

## Why It Matters

ScriptMCP is broader than a simple script runner. It covers the full script lifecycle, database-backed persistence, reusable helper code, scheduling, output routing, and token-saving delivery modes. The wiki needs to reflect that full product surface, not just script creation and execution.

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

1. The agent decides which ScriptMCP tool to use based on your request.
2. ScriptMCP compiles code scripts with Roslyn and stores both source and compiled assemblies in SQLite.
3. Scripts can be executed in-process or as subprocesses depending on the task.
4. Output can go back to the agent or be routed directly to token-free destinations.
5. Scripts persist across restarts and can be updated, exported, imported, scheduled, chained, and reused across databases.

## What ScriptMCP Can Do

- Create, inspect, update, delete, import, export, compile, and search reusable scripts
- Run code scripts in-process or out-of-process
- Launch parallel subprocess work with `call_process` and `ScriptMCP.Proc`
- Persist scripts and assemblies in a local SQLite database
- Switch between multiple databases at runtime
- Schedule scripts for recurring execution
- Route output to the agent, terminal windows, terminal tabs, files, or Telegram
- Use `#r` and `#load` to build larger reusable script systems
- Chain scripts together with `ScriptMCP.Call`, `ScriptMCP.Proc`, and output-driven workflows

## Start Here

- [[Getting Started]] for the shortest path from install to first working script
- [[Installation and Registration]] for client setup and registration details
- [[First Scripts]] for your first code script, parameterized script, and instructions script

## Browse by Category

### Core Concepts

- [[How ScriptMCP Works]]
- [[Script Lifecycle]]
- [[Script Types]]
- [[Scripting Environment]]
- [[Directives]]
- [[Output Instructions]]

### Features

- [[Terminal and Token-Free Output]]
- [[Telegram Notifications]]
- [[Scheduling]]
- [[Database Management]]
- [[Inter-Script Communication]]
- [[Import and Export]]
- [[Parallel Execution]]
- [[Multi-Database Workflows]]

### Tool Reference

- [[MCP Tools Overview]]
- [[Script Management Tools]]
- [[Execution Tools]]
- [[Database Tools]]
- [[Scheduling Tools]]
- [[CLI Reference]]

### Recipes and Support

- [[Cookbook]]
- [[Common Workflows]]
- [[Example Scripts]]
- [[FAQ]]
- [[Troubleshooting]]
- [[Limits and Gotchas]]

## Browse by Task

- I want to get ScriptMCP installed and registered: [[Installation and Registration]]
- I want to create my first reusable script: [[Getting Started]]
- I want to understand code scripts vs instructions scripts: [[Script Types]]
- I want to schedule recurring automation: [[Scheduling]]
- I want to send output to terminal windows, files, or Telegram: [[Terminal and Token-Free Output]] and [[Telegram Notifications]]
- I want to move scripts in and out of files: [[Import and Export]]
- I want to split scripts across multiple databases: [[Multi-Database Workflows]]
- I want exact tool-by-tool documentation: [[MCP Tools Overview]]

## Examples

### Agent example

```text
You:    create a script that returns exactly the current time
Agent:  Script 'get_time' created successfully.

You:    what time is it?
Agent:  10:07:39 pm
```

### Scheduled example

```text
You:    schedule get_stock_price to run every 5 minutes with symbol AAPL
Agent:  Scheduled task created and started.

You:    what was the last stock price result?
Agent:  AAPL: $266.86 (+3.37, +1.28%)
```

### Token-free output example

```text
You:    show me my tech watchlist in a new window
Agent:  (opens a new Windows Terminal window with the table and returns no table data to the agent)
```

## Common Pitfalls

- Thinking ScriptMCP only creates scripts. It also supports import/export, scheduling, database switching, output routing, and composition.
- Looking only at tool reference pages. For actual usage patterns, the feature and recipe pages matter just as much.
- Expecting the home page to be full reference documentation. It is a navigation page; deeper pages hold the detail.

## Related Pages

- [[Getting Started]]
- [[Installation and Registration]]
- [[How ScriptMCP Works]]
- [[MCP Tools Overview]]

## Next Steps

- Start with [[Getting Started]] if you want the fastest path to first success.
- Read [[How ScriptMCP Works]] if you want the runtime model first.
- Jump to [[Scheduling]] or [[Terminal and Token-Free Output]] if you are exploring advanced features.
