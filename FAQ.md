# FAQ

This page answers common high-level ScriptMCP questions. It is intentionally short. Detailed failure diagnosis belongs in [[Troubleshooting]], and deeper product behavior belongs in the concept, feature, and reference pages.

## What This Covers

- common first-time questions
- short answers about installation, storage, script types, runtime limits, and scheduling

## Why It Matters

The FAQ should remove common confusion quickly without forcing users to scan long reference pages. It is not the place for full debugging walkthroughs or full tool documentation.

## How It Works

Use this page when you need a short answer fast. If the answer points to a deeper topic, follow the linked page rather than treating the FAQ as the full explanation.

## Key Concepts

### What is ScriptMCP?

ScriptMCP is a runtime and reusable toolbelt for AI agents. It lets agents create, store, update, export, import, schedule, and execute reusable C# scripts through MCP rather than relying only on a fixed built-in toolset.

### Do I need the .NET SDK installed?

No. ScriptMCP is distributed as a self-contained executable and bundles the .NET runtime and Roslyn compiler it needs.

### Where are scripts stored?

Scripts are stored in a SQLite database. See [[Database Management]] for default paths and multi-database workflows.

### Can I use multiple databases?

Yes. ScriptMCP can switch databases at runtime. See [[Database Management]] and [[Multi-Database Workflows]].

### Can I use NuGet packages?

No. ScriptMCP is self-contained and does not do NuGet restore. Use built-in runtime assemblies or external DLLs via `#r`.

### Why can’t I use `await` directly?

The generated entry point is not async-friendly by default. Use `.Result` or `.GetAwaiter().GetResult()` for async calls.

### What parameter types are supported?

`string`, `int`, `long`, `double`, `float`, and `bool`.

### What is the difference between `#r` and `#load`?

- `#r` references a compiled DLL
- `#load` includes source from another file as a separate compilation unit

See [[Directives]] for the full explanation.

### When should I use `ScriptMCP.Call()` vs `ScriptMCP.Proc()`?

- use `ScriptMCP.Call()` for synchronous in-process reuse
- use `ScriptMCP.Proc()` for subprocess and parallel patterns

See [[Inter-Script Communication]] and [[Parallel Execution]].

### Can I schedule scripts?

Yes. ScriptMCP supports recurring execution through OS schedulers. See [[Scheduling]] and [[Scheduling Tools]].

## Examples

### Example: switching databases

```text
You:    switch to work database
Agent:  Switched to work.db
```

### Example: scheduling

```text
You:    schedule get_btc_price every 5 minutes
Agent:  Scheduled task created and started.
```

## Common Pitfalls

- expecting the FAQ to replace the feature and reference pages
- using the FAQ for debugging when [[Troubleshooting]] is the right page
- reading a short answer and missing the linked page with the real detail

## Related Pages

- [[Troubleshooting]]
- [[Database Management]]
- [[Directives]]
- [[Scheduling]]

## Next Steps

- Read [[Troubleshooting]] if you have a concrete failure or error.
- Read [[Database Management]], [[Directives]], or [[Scheduling]] for the deeper operational detail behind the short answers here.
