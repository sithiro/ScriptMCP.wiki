# ScriptMCP Wiki

**ScriptMCP** is a generative tooling runtime that lets AI agents create, compile, and execute C# scripts on the fly via the Model Context Protocol (MCP). Scripts persist in a local SQLite database and survive server restarts — no redeployment needed.

## Quick Links

| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation, first script, basic concepts |
| [[Script Types]] | Code scripts vs Instructions scripts |
| [[Scripting Environment]] | .NET 9 / C# 13, available namespaces, parameter types |
| [[Directives]] | `#r` (assembly references) and `#load` (file inclusion) |
| [[Inter-Script Communication]] | `ScriptMCP.Call()`, `ScriptMCP.Proc()`, script chaining |
| [[Output Instructions]] | Controlling how AI presents script results |
| [[Database Management]] | Switching databases, multi-db workflows |
| [[Scheduling]] | Recurring tasks via Task Scheduler / cron |
| [[CLI Reference]] | Command-line arguments and execution modes |
| [[MCP Tools Reference]] | All 20 MCP tools with parameters and examples |
| [[Cookbook]] | Recipes for common patterns |
| [[FAQ]] | Frequently asked questions and gotchas |

## How It Works

```
AI Agent ──► MCP Protocol ──► ScriptMCP Server ──► .NET 9 ──► Execute ──┐
   ▲                                │                                   │
   │                                ▼                                   │
   │                          Roslyn Compiler                           │
   │                                │                                   │
   │                                ▼                                   │
   │                          SQLite Database                           │
   │                       (scripts + assemblies)                       │
   │                                                                    │
   └──────────────────────── Result ◄───────────────────────────────────┘
```

1. The AI agent calls `create_script` with C# source code
2. ScriptMCP compiles it via Roslyn and stores both source and assembly in SQLite
3. The agent calls `call_script` to execute it — output goes to stdout
4. Scripts persist across sessions and can be inspected, updated, exported, or scheduled

## Key Concepts

- **20 MCP tools** for script lifecycle, execution, database management, and scheduling
- **Two script types**: `code` (compiled C#) and `instructions` (plain English workflows)
- **Roslyn compilation** at creation time — errors are caught before scripts are stored
- **Inter-script calls** via `ScriptMCP.Call()` (sync) and `ScriptMCP.Proc()` (parallel)
- **Directives**: `#r` for external DLL references, `#load` for file inclusion
- **Scheduled tasks** via Windows Task Scheduler or cron
- **Multiple databases** — switch at runtime without restarting
