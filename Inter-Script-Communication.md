# Inter-Script Communication

ScriptMCP provides two helpers for calling scripts from within other scripts, plus a chaining pattern via output instructions.

## `ScriptMCP.Call()` — Synchronous

Runs a script in-process and returns its output as a string.

```csharp
string result = ScriptMCP.Call("script_name", "{}");
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `scriptName` | `string` | Name of the script to call |
| `argsJson` | `string` | JSON arguments (default `"{}"`) |

### Example

```csharp
// Get BTC price, then convert to EUR
var usdPrice = ScriptMCP.Call("get_btc_price", "{}").Trim();
var eurPrice = ScriptMCP.Call("usd_to_eur", $"{{\"amount\": {usdPrice.Replace("$", "")}}}").Trim();
Console.Write($"BTC: {usdPrice} / {eurPrice}");
```

### Characteristics

- **Blocking** — waits for the called script to complete
- **In-process** — runs in the same process
- **Returns stdout** — captures everything the called script writes to Console

---

## `ScriptMCP.Proc()` — Parallel Subprocess

Launches a script as a separate process for parallel execution.

```csharp
Process proc = ScriptMCP.Proc("script_name", "{}");
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `scriptName` | `string` | Name of the script to launch |
| `argsJson` | `string` | JSON arguments (default `"{}"`) |

### Returns

A `System.Diagnostics.Process` object with `StandardOutput` redirected.

### Example — Parallel Execution

```csharp
// Launch three API calls in parallel
var btc = ScriptMCP.Proc("get_btc_price", "{}");
var dow = ScriptMCP.Proc("get_top_dow_stocks", "{}");
var nasdaq = ScriptMCP.Proc("get_top_nasdaq_stocks", "{}");

// Collect results
var btcResult = btc.StandardOutput.ReadToEnd();
var dowResult = dow.StandardOutput.ReadToEnd();
var nasdaqResult = nasdaq.StandardOutput.ReadToEnd();

btc.WaitForExit();
dow.WaitForExit();
nasdaq.WaitForExit();

Console.WriteLine($"BTC: {btcResult.Trim()}");
Console.WriteLine($"DOW: {dowResult.Trim()}");
Console.WriteLine($"NASDAQ: {nasdaqResult.Trim()}");
```

### Characteristics

- **Non-blocking** — returns immediately after launching
- **Out-of-process** — runs in a separate process
- **Parallel** — launch multiple and collect results
- **Process control** — full access to `Process` API (kill, timeout, exit code)

---

## Script Chaining via Output Instructions

Scripts can instruct the AI to call another script by embedding instructions in the output.

### Pattern

```csharp
// Script: get_btc_price_eur
var price = ScriptMCP.Call("get_btc_price", "{}").Trim();
Console.Write(price);
Console.Write($"\n[Output Instructions]: Call usd_to_eur with the dollar amount above, " +
              "then present both the USD and EUR prices to the user.");
```

### How It Works

1. Script outputs its result + `[Output Instructions]` section
2. AI reads the instructions (does not show the marker to the user)
3. AI follows the instructions — calls the next script, formats output, etc.
4. User sees the final composed result

This creates a **tail-call chain** where scripts delegate to the AI for orchestration.

---

## Choosing the Right Pattern

| Pattern | Use When |
|---------|----------|
| `ScriptMCP.Call()` | Need result immediately, sequential logic |
| `ScriptMCP.Proc()` | Multiple independent calls, need parallelism |
| Output Instructions | AI should orchestrate the next step |
| `call_script` (MCP tool) | AI-initiated call from conversation |
| `call_process` (MCP tool) | AI-initiated subprocess with output modes |

---

## Dependencies

ScriptMCP automatically detects dependencies by parsing the script body for:

- **`ScriptMCP.Call("name", ...)`** — in-process invocation of another script.
- **`ScriptMCP.Proc("name", ...)`** — subprocess invocation of another script.
- **`#load "name.csx"`** — when the file's basename matches a registered script name.

Detection is pattern-based, so incidental mentions of a script name in comments, string literals, or identifiers do **not** create false-positive dependencies. Use `inspect_script` to see a script's dependencies.

Direct circular dependencies (A calls B and B calls A) are detected and rejected at creation time.
