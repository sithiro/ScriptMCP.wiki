# Script Types

ScriptMCP supports two script types: `code` and `instructions`. This page explains what each type does, when to use it, how they differ, and the tradeoffs that matter when building a reusable script library.

## What This Covers

- What `code` scripts are
- What `instructions` scripts are
- When to choose one over the other
- How parameters and compilation behave across the two types

## Why It Matters

Choosing the wrong script type leads to brittle workflows. `code` scripts are best when you need deterministic execution and exact behavior. `instructions` scripts are best when the workflow depends on agent judgment, synthesis, or multi-step reasoning across tools.

## How It Works

ScriptMCP stores the script type as part of the script definition.

- `code` scripts are compiled C# and executed by the runtime
- `instructions` scripts are stored as plain text and interpreted by the agent as reusable guidance

Only `code` scripts are compiled into assemblies. `instructions` scripts rely on the agent to follow the stored steps at call time.

## Key Concepts

### `code` scripts

`code` scripts are C# source compiled and executed at runtime.

Characteristics:

- written like top-level `Program.cs` code or classic `Program.Main`
- compiled on creation
- blocked from storage if compilation fails
- best for exact formatting, calculations, API calls, transformations, and deterministic utilities

Example:

```csharp
Console.Write($"Hello, {name}! Welcome to ScriptMCP.");
```

### `instructions` scripts

`instructions` scripts are reusable plain-English workflows.

Characteristics:

- stored as text, not compiled
- read and followed by the agent
- support parameter substitution such as `{company}`
- best for synthesis, research, branching workflows, and tasks where agent judgment matters

Example:

```text
1. Search Yahoo Finance for the ticker symbol matching "{company}"
2. Retrieve the current stock price and 24-hour change
3. Return the symbol, company name, exchange, and price
```

### Parameters

Both script types can use parameters, but `code` scripts expose typed variables directly in execution while `instructions` scripts use parameter substitution in the stored text.

Supported parameter types:

- `string`
- `int`
- `long`
- `double`
- `float`
- `bool`

### Compilation behavior

For `code` scripts:

- compilation happens when the script is created
- compilation also happens on relevant updates
- failed compilation blocks persistence

For `instructions` scripts:

- there is no Roslyn compilation step
- the key concern is whether the instructions clearly match the intended workflow

## Examples

### Example: `code` script

```csharp
var client = new HttpClient();
client.DefaultRequestHeaders.Add("User-Agent", "ScriptMCP/1.0");
var response = client.GetStringAsync("https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd")
    .GetAwaiter().GetResult();
var json = System.Text.Json.JsonDocument.Parse(response);
var price = json.RootElement.GetProperty("bitcoin").GetProperty("usd").GetDecimal();
Console.Write($"${price:N2}");
```

### Example: `instructions` script

```text
1. Search Yahoo Finance for the ticker symbol matching "{company}"
2. Retrieve the current stock price and 24-hour change
3. Format the result as:
   {company} ({symbol}): $XX.XX (±X.XX%)
4. If the market is closed, note the closing time
```

### Choosing between them

| Use Case | Recommended Type | Reason |
| -------- | ---------------- | ------ |
| API calls and exact data processing | `code` | Deterministic and repeatable |
| Research and summarization | `instructions` | Agent judgment matters |
| Formatting and calculations | `code` | Exact output is easier to guarantee |
| Multi-step decision workflows | `instructions` | Flexible branching is easier |
| Reusable utilities | `code` | Stable and exact behavior |

## Common Pitfalls

- Using `instructions` when exact deterministic output is required
- Using `code` when the workflow really needs agent synthesis and tool orchestration
- Forgetting that only `code` scripts are compiled and blocked on compilation errors
- Treating parameter substitution in `instructions` like typed runtime variables

## Related Pages

- [[How ScriptMCP Works]]
- [[Script Lifecycle]]
- [[Scripting Environment]]
- [[Output Instructions]]

## Next Steps

- Read [[Scripting Environment]] for the runtime capabilities available to `code` scripts.
- Read [[Output Instructions]] to understand how script results are shaped for presentation.
- Read [[Script Lifecycle]] to understand how both types are created, inspected, updated, and reused.
