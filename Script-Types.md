# Script Types

ScriptMCP supports two script types: **code** and **instructions**.

## Code Scripts

Code scripts are C# source compiled and executed at runtime via Roslyn.

### Basics

- Write top-level C# like a `Program.cs` file
- Target .NET 9 and C# 13
- Output via `Console.Write()` or `Console.WriteLine()`
- Compiled on creation — errors prevent storage

### Example

```csharp
var client = new HttpClient();
client.DefaultRequestHeaders.Add("User-Agent", "ScriptMCP/1.0");
var response = client.GetStringAsync("https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd")
    .GetAwaiter().GetResult();
var json = System.Text.Json.JsonDocument.Parse(response);
var price = json.RootElement.GetProperty("bitcoin").GetProperty("usd").GetDecimal();
Console.Write($"${price:N2}");
```

### Parameters

Parameters are defined as a JSON array during creation:

```json
[
  {"name": "symbol", "type": "string", "description": "Stock ticker symbol"},
  {"name": "count", "type": "int", "description": "Number of results"}
]
```

Supported types: `string` (default), `int`, `long`, `double`, `float`, `bool`.

Parameters are auto-parsed from the JSON payload and exposed as typed variables:

```csharp
// Parameters 'symbol' (string) and 'count' (int) are available directly
Console.Write($"Looking up {symbol}, returning {count} results");
```

The raw JSON payload is also available via `args[0]` and `scriptArgs` dictionary.

### Code Formats

ScriptMCP supports both top-level statements and classic `Program.Main`:

**Top-level statements:**
```csharp
Console.Write("Hello!");
```

**Classic entry point:**
```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.Write("Hello!");
    }
}
```

### Async Handling

The entry point is not async-friendly by default. For async calls:

```csharp
// Option 1: .Result
var response = client.GetStringAsync(url).Result;

// Option 2: .GetAwaiter().GetResult()
var response = client.GetStringAsync(url).GetAwaiter().GetResult();
```

## Instructions Scripts

Instructions scripts contain plain English guidance that the AI agent reads and follows.

### Basics

- Not compiled — stored as plain text
- Agent reads the instructions and follows them to compose a response
- Support `{paramName}` substitution for dynamic values
- The raw instruction text is **not** returned to the user

### Example

```
1. Search Yahoo Finance for the ticker symbol matching "{company}"
2. Retrieve the current stock price and 24-hour change
3. Format the result as:
   {company} ({symbol}): $XX.XX (±X.XX%)
4. If the market is closed, note the closing time
```

### When to Use Instructions vs Code

| Use Case | Type | Why |
|----------|------|-----|
| API calls, data processing | Code | Deterministic, fast, repeatable |
| Multi-step AI workflows | Instructions | Leverages AI judgment and tool access |
| Calculations, formatting | Code | Precise, type-safe |
| Research, summarization | Instructions | AI excels at synthesis |
| Reusable utilities | Code | Consistent behavior |
| Complex decision trees | Instructions | Flexible branching |

## Compilation

Code scripts are compiled via Roslyn on creation. If compilation fails:

1. The script is **not** stored in the database
2. Error diagnostics are returned to the agent
3. The agent must fix errors and recreate

Only successfully compiled scripts persist. This guarantees every stored script is valid and executable.

Updates to source-affecting fields (`body`, `parameters`, `script_type`) trigger automatic recompilation. If recompilation fails, the update is rejected.
