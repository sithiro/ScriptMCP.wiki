# Scripting Environment

ScriptMCP scripts run on **.NET 9** with **C# 13** language features.

## Auto-Included Namespaces

These namespaces are available without `using` directives:

| Namespace | Common Uses |
|-----------|-------------|
| `System` | Math, Convert, DateTime, Environment |
| `System.Collections.Generic` | List, Dictionary, HashSet |
| `System.Globalization` | CultureInfo, number/date formatting |
| `System.IO` | File, Directory, Path, Stream |
| `System.Linq` | LINQ queries (.Where, .Select, .OrderBy) |
| `System.Net` | WebUtility, IPAddress |
| `System.Net.Http` | HttpClient, HttpRequestMessage |
| `System.Text` | StringBuilder, Encoding |
| `System.Text.RegularExpressions` | Regex |
| `System.Threading.Tasks` | Task, Task\<T\> |

### Additional Namespaces

Add any other `System.*` namespace with a `using` directive at the top:

```csharp
using System.Text.Json;
using System.Diagnostics;

var doc = JsonDocument.Parse(args[0]);
var proc = Process.Start("cmd", "/c echo hello");
```

## Available Assembly References

All `System.*.dll` assemblies from the .NET 9 runtime are available. This includes:

- `System.Text.Json` — JSON parsing and serialization
- `System.Net.Http` — HTTP client
- `System.Diagnostics.Process` — Shell commands
- `System.Xml` — XML processing
- `System.Data` — ADO.NET basics
- `System.Security.Cryptography` — Hashing, encryption
- `System.IO.Compression` — Zip, GZip

## Disposable Resources

Prefer classic `using (...) {}` statements for disposables instead of `using var ...;`.

```csharp
using (var doc = JsonDocument.Parse(args[0]))
{
    var value = doc.RootElement.GetProperty("key").GetString();
    Console.Write(value);
}
```

## Not Available

| Library | Alternative |
|---------|-------------|
| NuGet packages | Not supported — ScriptMCP is self-contained |
| `Newtonsoft.Json` | Use `System.Text.Json` |
| `System.Management` | Use `System.Diagnostics.Process` |
| External assemblies (by default) | Use `#r` directive — see [[Directives]] |

## Parameter System

### Defining Parameters

```json
[
  {"name": "city", "type": "string", "description": "City name"},
  {"name": "days", "type": "int", "description": "Forecast days"},
  {"name": "celsius", "type": "bool", "description": "Use Celsius"}
]
```

### Accessing Parameters

Parameters are auto-parsed and available as typed variables:

```csharp
// 'city' is string, 'days' is int, 'celsius' is bool
Console.Write($"Forecast for {city}: {days} days in {(celsius ? "C" : "F")}");
```

### Alternative Access

```csharp
// Raw JSON string
var json = args[0];  // e.g., {"city":"London","days":5,"celsius":true}

// Compatibility dictionary
var city = scriptArgs["city"];  // always string from dictionary
```

### Supported Types

| Type | C# Type | JSON Example |
|------|---------|--------------|
| `string` | `string` | `"hello"` |
| `int` | `int` | `42` |
| `long` | `long` | `9999999999` |
| `double` | `double` | `3.14` |
| `float` | `float` | `2.5` |
| `bool` | `bool` | `true` |

## Common Patterns

### HTTP Request
```csharp
var client = new HttpClient();
client.DefaultRequestHeaders.Add("User-Agent", "ScriptMCP/1.0");
var response = client.GetStringAsync("https://api.example.com/data").GetAwaiter().GetResult();
Console.Write(response);
```

### JSON Parsing
```csharp
using System.Text.Json;

using (var doc = JsonDocument.Parse(args[0]))
{
    var value = doc.RootElement.GetProperty("key").GetString();
    Console.Write(value);
}
```

### Shell Command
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

### File Operations
```csharp
var content = File.ReadAllText(@"C:\data\input.txt");
var lines = content.Split('\n').Where(l => l.Contains("ERROR"));
Console.Write(string.Join("\n", lines));
```
