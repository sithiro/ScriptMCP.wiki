# Directives

ScriptMCP supports two C# script directives for extending the compilation environment: `#r` for assembly references and `#load` for file inclusion.

## `#r` — Assembly Reference

Reference an external .NET DLL to use its types in your script.

### Syntax

```csharp
#r "path/to/assembly.dll"
```

### Rules

- Directives must appear at the **top of the script**, before any code
- Paths can be absolute or relative (resolved against the database directory)
- Both forward slashes (`/`) and backslashes (`\`) work on Windows
- The referenced DLL must be a valid .NET assembly
- `#r "nuget: ..."` is **not supported** — ScriptMCP is self-contained and does not require the .NET SDK

### Example

Given a DLL containing:
```csharp
namespace MathLib;

public static class Calculator
{
    public static double CircleArea(double r) => Math.PI * r * r;
    public static int Factorial(int n) => n <= 1 ? 1 : n * Factorial(n - 1);
}
```

Reference and use it:
```csharp
#r "C:/libs/MathLib.dll"

Console.WriteLine($"Area: {MathLib.Calculator.CircleArea(5):F2}");
Console.WriteLine($"10! = {MathLib.Calculator.Factorial(10)}");
```

Output:
```
Area: 78.54
10! = 3628800
```

### Building DLLs for `#r`

DLLs built via Roslyn (class library output) work best. Standard `dotnet build` output from `bin/Debug` or `bin/Release` also works.

You can also use ScriptMCP's `compile_script` to export an existing script as a DLL, but note that compiled scripts use internal types (top-level statements compile to a non-public `Program` class), so they're not directly callable via `#r`. For script-to-script calls, use `ScriptMCP.Call()` instead — see [[Inter-Script Communication]].

### Runtime Resolution

At runtime, referenced DLLs are loaded via `AssemblyLoadContext`. ScriptMCP registers a `Resolving` handler so the assembly can be found even if it's not in the default probing paths.

---

## `#load` — File Inclusion

Include C# source from an external file as a separate compilation unit.

### Syntax

```csharp
#load "path/to/helper.csx"
```

### Rules

- Directives must appear at the **top of the script**, before any code
- Loaded files become **separate syntax trees** in the compilation — they are not text-inlined
- Code in loaded files must be in **classes or structs**, not bare top-level statements
- Circular references are detected and rejected (max depth: 10)
- Loaded files can contain their own `#r` and `#load` directives (nested)

### Example

**helper.csx:**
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

**Script:**
```csharp
#load "C:/helpers/helper.csx"

Console.WriteLine(FormatHelper.Banner("Hello!"));
```

Output:
```
==========
| Hello! |
==========
```

### Important: No Top-Level Statements in Loaded Files

Since loaded files are separate compilation units, they **cannot** contain bare top-level statements:

```csharp
// BAD - won't compile
string GetGreeting() => "Hello!";
```

```csharp
// GOOD - wrap in a class
public static class Helpers
{
    public static string GetGreeting() => "Hello!";
}
```

---

## Combining `#r` and `#load`

Both directives can be used together:

```csharp
#r "C:/libs/DemoLib.dll"
#load "C:/helpers/FormatHelper.csx"

var greeting = DemoLib.MathHelper.Greet("ScriptMCP");
Console.WriteLine(FormatHelper.Banner(greeting));
```

Output:
```
====================================
| Hello from DemoLib, ScriptMCP! |
====================================
```

### Nested Directives

Loaded files can reference other files and DLLs:

**utils.csx:**
```csharp
#r "C:/libs/MathLib.dll"
#load "C:/helpers/format.csx"

public static class Utils
{
    public static string FormatArea(double r)
        => FormatHelper.Banner($"Area = {MathLib.Calculator.CircleArea(r):F2}");
}
```

---

## Error Handling

| Scenario | Error Message |
|----------|---------------|
| File not found | `#r directive error: file not found: 'path'` |
| Invalid assembly | `#r directive error: 'path' is not a valid .NET assembly` |
| NuGet reference | `#r "nuget:" directives are not supported...` |
| Missing #load file | `#load directive error: file not found: 'path'` |
| Circular #load | `#load directive error: circular reference detected: 'path'` |
| Too deep nesting | `#load directive error: maximum nesting depth (10) exceeded` |
