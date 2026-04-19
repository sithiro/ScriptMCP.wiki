# Inter-Script Communication

ScriptMCP supports script-to-script composition through `ScriptMCP.Call()`, `ScriptMCP.Proc()`, and output-driven chaining patterns. This page explains how to combine scripts, when to use synchronous vs subprocess composition, and where output instructions fit in.

## What This Feature Does

Inter-script communication lets one script use another script as a reusable building block. This enables composition, helper-script reuse, sequential pipelines, and parallel subprocess execution.

## When to Use It

Use inter-script communication when:

- one script should reuse another script’s result
- you want shared helper behavior without duplicating logic
- you want to launch multiple independent script calls in parallel
- you want one script to delegate formatting or follow-on actions to the agent

## How It Works

ScriptMCP exposes two direct helpers inside code scripts:

- `ScriptMCP.Call(scriptName, argsJson)` for synchronous in-process calls
- `ScriptMCP.Proc(scriptName, argsJson)` for out-of-process subprocess calls

There is also a looser chaining pattern where a script emits output instructions and the agent performs the next step.

## Main Commands or Tools

- `ScriptMCP.Call()`
- `ScriptMCP.Proc()`
- output-driven chaining via `[Output Instructions]`

## Examples

### Synchronous in-process call

```csharp
var usdPrice = ScriptMCP.Call("get_btc_price", "{}").Trim();
var eurPrice = ScriptMCP.Call("usd_to_eur", $"{{\"amount\": {usdPrice.Replace("$", "")}}}").Trim();
Console.Write($"BTC: {usdPrice} / {eurPrice}");
```

Characteristics:

- blocking
- in-process
- returns captured stdout

### Parallel subprocess calls

```csharp
var btc = ScriptMCP.Proc("get_btc_price", "{}");
var dow = ScriptMCP.Proc("get_top_dow_stocks", "{}");
var nasdaq = ScriptMCP.Proc("get_top_nasdaq_stocks", "{}");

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

Characteristics:

- non-blocking at launch
- subprocess execution
- good for independent calls and parallelism

### Output-driven chaining

```csharp
var price = ScriptMCP.Call("get_btc_price", "{}").Trim();
Console.Write(price);
Console.Write("\n[Output Instructions]: Call usd_to_eur with the dollar amount above, then present both the USD and EUR prices.");
```

## Common Patterns

- helper scripts reused synchronously via `ScriptMCP.Call`
- fan-out subprocess work via `ScriptMCP.Proc`
- script returns raw data, agent handles presentation through output instructions
- composition of small focused scripts rather than one large all-in-one script

## Pitfalls and Limits

- use `ScriptMCP.Call()` when you need the result immediately and sequentially
- use `ScriptMCP.Proc()` only when the tasks are independent enough to benefit from subprocess execution
- direct circular dependencies are rejected
- sometimes directives or helper files are a better fit than script-to-script calls

## Related Pages

- [[Output Instructions]]
- [[Parallel Execution]]
- [[Directives]]
- [[Script Lifecycle]]

## Next Steps

- Read [[Parallel Execution]] if your main interest is subprocess concurrency.
- Read [[Output Instructions]] if you want the agent to orchestrate follow-on actions.
- Read [[Directives]] if shared code files or DLL references fit better than direct script calls.
