# Scripting Environment

ScriptMCP code scripts run on `.NET 9` with `C# 13` language features. This page explains the runtime environment, auto-included namespaces, parameter model, available references, common patterns, and important constraints.

## What This Covers

- The runtime and language version
- Auto-included namespaces
- Additional namespaces and available assemblies
- Parameter binding and `scriptArgs`
- Common coding patterns
- Unsupported or constrained features

## Why It Matters

Most ScriptMCP code scripts are small, but they are still real C# programs. Knowing what is already available, what is not available, and how parameters are exposed prevents wasted time and avoids writing scripts that compile locally but fail in ScriptMCP.

## How It Works

Code scripts are compiled inside the ScriptMCP runtime against the .NET 9 runtime assemblies. ScriptMCP auto-includes a set of common namespaces and binds declared parameters from the input JSON payload so scripts can access them directly as typed variables.

## Key Concepts

### Runtime and language level

- Runtime: `.NET 9`
- Language: `C# 13`

### Auto-included namespaces

These namespaces are available without extra `using` directives:

| Namespace | Common Uses |
| --------- | ----------- |
| `System` | `Math`, `Convert`, `DateTime`, `Environment` |
| `System.Collections.Generic` | `List`, `Dictionary`, `HashSet` |
| `System.Globalization` | `CultureInfo`, number/date formatting |
| `System.IO` | `File`, `Directory`, `Path`, `Stream` |
| `System.Linq` | LINQ queries |
| `System.Net` | `WebUtility`, `IPAddress` |
| `System.Net.Http` | `HttpClient` |
| `System.Text` | `StringBuilder`, `Encoding` |
| `System.Text.RegularExpressions` | `Regex` |
| `System.Threading.Tasks` | `Task`, `Task<T>` |

### Additional namespaces

You can add other runtime namespaces with normal `using` directives:

```csharp
using System.Text.Json;
using System.Diagnostics;
```

### Available assembly references

All `System.*.dll` assemblies from the .NET 9 runtime are available. Common examples include:

- `System.Text.Json`
- `System.Net.Http`
- `System.Diagnostics.Process`
- `System.Xml`
- `System.Data`
- `System.Security.Cryptography`
- `System.IO.Compression`

### Parameter system

Parameters are declared as metadata and then auto-bound from the JSON payload.

Example parameter declaration:

```json
[
  {"name": "city", "type": "string", "description": "City name"},
  {"name": "days", "type": "int", "description": "Forecast days"},
  {"name": "celsius", "type": "bool", "description": "Use Celsius"}
]
```

Example access:

```csharp
Console.Write($"Forecast for {city}: {days} days in {(celsius ? "C" : "F")}");
```

You also still have:

- `args[0]` for the raw JSON payload
- `scriptArgs` as a compatibility dictionary of string values

Supported parameter types:

- `string`
- `int`
- `long`
- `double`
- `float`
- `bool`

### Disposal pattern

Prefer classic `using (...) {}` statements for disposables:

```csharp
using (var doc = JsonDocument.Parse(args[0]))
{
    var value = doc.RootElement.GetProperty("key").GetString();
    Console.Write(value);
}
```

### Important limits

Not available or constrained:

- NuGet packages are not supported
- `Newtonsoft.Json` is not available by default; use `System.Text.Json`
- the generated entry point is not async-friendly by default
- external assemblies require `#r`

## Examples

### HTTP request

```csharp
var client = new HttpClient();
client.DefaultRequestHeaders.Add("User-Agent", "ScriptMCP/1.0");
var response = client.GetStringAsync("https://api.example.com/data").GetAwaiter().GetResult();
Console.Write(response);
```

### JSON parsing

```csharp
using System.Text.Json;

using (var doc = JsonDocument.Parse(args[0]))
{
    var value = doc.RootElement.GetProperty("key").GetString();
    Console.Write(value);
}
```

### Shell command

```csharp
using System.Diagnostics;

var psi = new ProcessStartInfo("cmd", "/c dir")
{
    RedirectStandardOutput = true,
    UseShellExecute = false
};
var proc = Process.Start(psi)!;
Console.Write(proc.StandardOutput.ReadToEnd());
proc.WaitForExit();
```

### File operations

```csharp
var content = File.ReadAllText(@"C:\data\input.txt");
var lines = content.Split('\n').Where(l => l.Contains("ERROR"));
Console.Write(string.Join("\n", lines));
```

## Common Pitfalls

- Writing scripts that assume NuGet package restore exists
- Using `await` as though the generated entry point were async-friendly
- Forgetting that `scriptArgs` values are strings even when typed parameters are also bound
- Reaching for external assemblies without using `#r`

## Related Pages

- [[Script Types]]
- [[Directives]]
- [[How ScriptMCP Works]]
- [[Script Lifecycle]]

## Next Steps

- Read [[Directives]] if you need external DLL references or loaded helper files.
- Read [[Script Types]] if you are deciding whether logic belongs in `code` or `instructions`.
- Read [[Script Lifecycle]] to see how code scripts are created, compiled, updated, and reused.
