# FAQ

## General

### What is ScriptMCP?

ScriptMCP is a generative tooling runtime for AI agents. It lets agents create, compile, and execute C# scripts on the fly via the Model Context Protocol (MCP). Unlike traditional MCP servers that ship with a fixed tool set, ScriptMCP lets the agent build its own tools at runtime.

### Do I need the .NET SDK installed?

No. ScriptMCP is published as a self-contained single-file executable that bundles the .NET 9 runtime. The Roslyn compiler is also embedded.

### Where are my scripts stored?

In a SQLite database. Default locations:
- **Windows**: `%LOCALAPPDATA%\ScriptMCP\scriptmcp.db`
- **macOS**: `~/Library/Application Support/ScriptMCP/scriptmcp.db`
- **Linux**: `~/.local/share/ScriptMCP/scriptmcp.db`

### Can I use multiple databases?

Yes. Just ask the agent to switch databases — e.g., "switch to work.db". See [[Database Management]].

---

## Scripting

### Why can't I use `await`?

The generated entry point is not async. Use `.Result` or `.GetAwaiter().GetResult()`:

```csharp
// Instead of: var response = await client.GetStringAsync(url);
var response = client.GetStringAsync(url).GetAwaiter().GetResult();
```

### Can I use NuGet packages?

No. ScriptMCP is self-contained and doesn't depend on the .NET SDK. Use `System.Text.Json` instead of `Newtonsoft.Json`, `HttpClient` instead of RestSharp, etc.

If you have a pre-compiled DLL, you can reference it via the `#r` directive — see [[Directives]].

### What namespaces are available without `using`?

`System`, `System.Collections.Generic`, `System.Globalization`, `System.IO`, `System.Linq`, `System.Net`, `System.Net.Http`, `System.Text`, `System.Text.RegularExpressions`, `System.Threading.Tasks`.

For anything else, add a `using` directive at the top of your script.

### Can I define classes in my script?

Yes. Top-level scripts can include class, struct, record, and enum definitions:

```csharp
var p = new Point(3, 4);
Console.Write($"Distance: {p.Distance():F2}");

record Point(double X, double Y)
{
    public double Distance() => Math.Sqrt(X * X + Y * Y);
}
```

### What parameter types are supported?

`string` (default), `int`, `long`, `double`, `float`, `bool`.

### My script compiled but gives wrong results. How do I debug?

Ask the agent to inspect the script with full details — e.g., "show me the source code for my_script". You can also use `Console.Error.WriteLine()` for debug output that doesn't affect the main result.

---

## Directives

### What's the difference between `#r` and `#load`?

- `#r "path.dll"` — references a compiled .NET assembly (DLL). You get access to its types and namespaces.
- `#load "path.csx"` — includes C# source code from a file as a separate compilation unit. The code must be in classes/structs, not bare statements.

### Why doesn't `#r "nuget: ..."` work?

ScriptMCP is self-contained and doesn't require or use the .NET SDK. NuGet package resolution needs the SDK's restore infrastructure. Use `#r` with a pre-compiled DLL instead.

### Why must `#load` files use classes?

Loaded files become separate syntax trees in the Roslyn compilation. C# only allows one file to have top-level statements, and that's your main script. Loaded files must wrap their code in classes or structs.

### Can I compile a script to a DLL and `#r` it from another script?

You can ask the agent to compile a script to a DLL, but compiled scripts use internal types (top-level statements compile to a non-public `Program` class), so they aren't callable via `#r`. For script-to-script calls, use `ScriptMCP.Call()` or `ScriptMCP.Proc()` inside your code instead.

---

## Inter-Script Communication

### When should I use `Call` vs `Proc`?

- `ScriptMCP.Call()` — synchronous, in-process, returns the result string. Use for sequential logic.
- `ScriptMCP.Proc()` — launches a subprocess, returns a `Process` object. Use when you need parallelism.

### Can scripts call each other recursively?

Direct circular dependencies (A calls B, B calls A) are detected and rejected at creation time. Indirect chains are allowed but be careful of infinite loops.

---

## Scheduling

### How do I see output from a scheduled task?

Ask the agent — e.g., "what was the last stock price result?" The agent reads the most recent output file from the `output/` directory alongside your database.

### What's the difference between normal and append mode?

- **Normal**: Each execution creates a new timestamped file (e.g., `script_2024-01-15_14-30-00.txt`)
- **Append**: All executions write to a single file (`script.txt`)

### Can I schedule with intervals less than 1 minute?

The minimum interval is 1 minute (Task Scheduler / cron limitation).

---

## Troubleshooting

### "Compilation failed" but my code looks correct

Common causes:
1. Missing `using` directive for a non-auto-included namespace
2. Using a NuGet package or unavailable assembly
3. Async code without `.Result` / `.GetAwaiter().GetResult()`
4. Bare functions in `#load` files (must be wrapped in classes)

### Script works in tests but not via MCP

Make sure the MCP server is running the latest build. If you modified the library code, you need to rebuild and restart the MCP server.

### "The file is locked" when rebuilding

The running MCP process locks its DLLs. Stop the MCP server, rebuild, then restart.
