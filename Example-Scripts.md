# Example Scripts

This page collects fuller ScriptMCP script examples that are meant to be adapted into real use. These are more complete than cookbook fragments and more reusable than one-off snippets.

## Overview

The examples below are intended to show realistic script shapes and use cases. They demonstrate how the scripting environment, parameters, directives, composition, and output patterns come together in complete scripts.

## Commands or Tools

These examples mainly illustrate:

- `code` scripts
- parameter binding
- `ScriptMCP.Call()`
- `ScriptMCP.Proc()`
- output instructions
- import/export and scheduling follow-up paths

## Parameters / Options

Many example scripts can be enhanced later with:

- stored parameters
- output instructions
- scheduling
- file export/import
- terminal or Telegram delivery

## Behavior Notes

- these examples are meant to be adapted, not copied blindly
- prefer focused scripts that do one thing clearly
- if an example becomes central to your workflow, export it to source and keep it under version control

## Examples

### Example: current time

```csharp
Console.Write(DateTime.Now.ToString("h:mm:ss tt").ToLower());
```

### Example: greeting with parameter

```csharp
Console.Write($"Hello, {name}! Welcome to ScriptMCP.");
```

### Example: fetch BTC price

```csharp
var client = new HttpClient();
client.DefaultRequestHeaders.Add("User-Agent", "ScriptMCP/1.0");
var json = client.GetStringAsync("https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd")
    .GetAwaiter().GetResult();
var doc = System.Text.Json.JsonDocument.Parse(json);
var price = doc.RootElement.GetProperty("bitcoin").GetProperty("usd").GetDecimal();
Console.Write($"${price:N2}");
```

### Example: compose two scripts

```csharp
var usdPrice = ScriptMCP.Call("get_btc_price", "{}").Trim();
var eurPrice = ScriptMCP.Call("usd_to_eur", $"{{\"amount\": {usdPrice.Replace("$", "")}}}").Trim();
Console.Write($"BTC: {usdPrice} / {eurPrice}");
```

### Example: emit output instructions

```csharp
Console.Write("AAPL,266.86,+1.28%");
Console.Write("\n[Output Instructions]: Present as a markdown table with columns Symbol, Price, Change");
```

### Example: use a helper file

```csharp
#load "C:/helpers/format.csx"

Console.Write(Fmt.Box("Hello, World!"));
```

## Related Pages

- [[Cookbook]]
- [[Common Workflows]]
- [[Script Types]]
- [[Scripting Environment]]

## Next Steps

- Read [[Cookbook]] for more granular patterns and building blocks.
- Read [[Common Workflows]] for operational flows around creation, reuse, export, and scheduling.
- Read [[Scripting Environment]] and [[Directives]] to adapt these examples safely.
