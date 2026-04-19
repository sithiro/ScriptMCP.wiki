# Parallel Execution

ScriptMCP supports parallel work through out-of-process execution. This page explains when parallel execution is useful, how subprocess-based concurrency works, and what patterns are safest in practice.

## What This Feature Does

Parallel execution allows multiple independent script runs to happen concurrently instead of sequentially. In ScriptMCP, this is typically done through subprocess-based execution rather than multiple in-process calls.

## When to Use It

Use parallel execution when:

- multiple independent calls can run at the same time
- one slow call should not block all other work
- you want separate process isolation
- the user wants multiple output tabs or views in parallel

## How It Works

Parallel execution in ScriptMCP typically uses:

- `call_process` for agent-initiated subprocess execution
- `ScriptMCP.Proc()` for script-initiated subprocess execution

The key idea is that subprocesses can be launched independently, their outputs can be collected separately, and they can complete in parallel.

## Main Commands or Tools

- `call_process`
- `ScriptMCP.Proc()`

## Examples

### Agent-driven parallel terminal tabs

```text
You:    show AMD, TSLA, and ABTC each in a new tab
Agent:  (launches three subprocess executions and opens three tabs)
```

### Script-driven parallel subprocesses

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

## Common Patterns

- independent market or API lookups
- one-tab-per-symbol output
- concurrent report generation
- fan-out then collect results

## Pitfalls and Limits

- parallel execution only helps when the work is actually independent
- subprocess parallelism adds orchestration overhead
- if the calling logic needs a strict sequential dependency, use `ScriptMCP.Call()` instead
- terminal output and parallel execution often pair well, but they solve different problems

## Related Pages

- [[Inter-Script Communication]]
- [[Terminal and Token-Free Output]]
- [[How ScriptMCP Works]]
- [[Scheduling]]

## Next Steps

- Read [[Inter-Script Communication]] for direct script composition patterns.
- Read [[Terminal and Token-Free Output]] if your parallel executions should surface visually in multiple tabs or windows.
- Read [[Scheduling]] if the parallel work should be recurring rather than one-off.
