# Script Types

ScriptMCP supports two script types: `code` and `instructions`. Code scripts have an additional `codeFormat` property — `top_level` (default, runnable) or `library` (load-only module). This page explains what each combination does, when to use it, and the tradeoffs that matter.

## How It Works

ScriptMCP stores the script type as part of the script definition.

- `code` scripts are compiled C# and executed (or loaded) by the runtime
- `instructions` scripts are stored as plain text and interpreted by the agent as reusable guidance

Only `code` scripts are compiled into assemblies. `instructions` scripts rely on the agent to follow the stored steps at call time.

## Key Concepts

### `code` scripts — `top_level` format (default)

Standard runnable scripts written like top-level `Program.cs` source.

Characteristics:

- written like top-level `Program.cs` code or classic `Program.Main`
- compiled on creation
- blocked from storage if compilation fails
- best for exact formatting, calculations, API calls, transformations, and deterministic utilities

Example:

```csharp
Console.Write($"Hello, {name}! Welcome to ScriptMCP.");
```

### `code` scripts — `library` format

Library scripts are compiled C# modules that cannot be executed directly. They exist solely to be included by other scripts via `#load`.

Characteristics:

- must contain classes or structs, not bare top-level statements
- compiled and stored like any other code script
- calling them directly returns an error
- consumed by other scripts with `#load "path.csx"` or by referencing them through the `dependencies` field
- best for shared helper code, utility classes, and reusable logic that multiple scripts need

Example library script body:

```csharp
public static class FormatHelper
{
    public static string Banner(string text)
    {
        var border = new string('=', text.Length + 4);
        return $"{border}\n| {text} |\n{border}";
    }
}
```

A script that uses it:

```csharp
#load "C:/helpers/FormatHelper.csx"

Console.Write(FormatHelper.Banner("Hello!"));
```

To create a library script, set `codeFormat` to `"library"` when calling `create_script`.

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

| Use Case | Recommended Type | Format | Reason |
| -------- | ---------------- | ------ | ------ |
| API calls and exact data processing | `code` | `top_level` | Deterministic and repeatable |
| Research and summarization | `instructions` | — | Agent judgment matters |
| Formatting and calculations | `code` | `top_level` | Exact output is easier to guarantee |
| Multi-step decision workflows | `instructions` | — | Flexible branching is easier |
| Reusable utilities | `code` | `top_level` | Stable and exact behavior |
| Shared helper classes | `code` | `library` | Multiple scripts load the same code |

## Common Pitfalls

- Using `instructions` when exact deterministic output is required
- Using `code` when the workflow really needs agent synthesis and tool orchestration
- Forgetting that only `code` scripts are compiled and blocked on compilation errors
- Treating parameter substitution in `instructions` like typed runtime variables
- Trying to call a `library` script directly — library scripts can only be consumed via `#load`

