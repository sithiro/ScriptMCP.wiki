# Directives

ScriptMCP supports two C# script directives for extending compilation and reuse: `#r` for assembly references and `#load` for file inclusion. This page explains what they do, how they are resolved, and where they fit into larger script systems.

## What This Covers

- `#r` syntax and behavior
- `#load` syntax and behavior
- nested directives
- path resolution rules
- common errors and constraints

## Why It Matters

Without directives, ScriptMCP scripts stay small and isolated. With directives, you can reference external assemblies, load shared helper files, and build larger reusable script ecosystems without copying logic into every script.

## How It Works

Directives are processed before normal code compilation. They must appear at the top of the script body before other code. ScriptMCP resolves references and loaded files, adds them to the compilation, and then compiles the final script graph.

## Key Concepts

### `#r` for assembly references

Use `#r` to reference a .NET DLL:

```csharp
#r "C:/libs/MathLib.dll"
```

Rules:

- directives must appear before normal code
- paths may be absolute or relative
- the target must be a valid .NET assembly
- `#r "nuget: ..."` is not supported

Example:

```csharp
#r "C:/libs/MathLib.dll"

Console.WriteLine($"Area: {MathLib.Calculator.CircleArea(5):F2}");
Console.WriteLine($"10! = {MathLib.Calculator.Factorial(10)}");
```

### `#load` for file inclusion

Use `#load` to include C# source from another file:

```csharp
#load "C:/helpers/helper.csx"
```

Rules:

- directives must appear before normal code
- loaded files are compiled as separate units, not text-inlined
- loaded files must contain classes or structs, not bare top-level statements
- nested `#r` and `#load` directives are supported
- circular references are detected

Example:

```csharp
#load "C:/helpers/helper.csx"

Console.WriteLine(FormatHelper.Banner("Hello!"));
```

### Nested directives

Loaded files can contain their own directives. This makes it possible to build layered helper systems, but it also means path resolution and circular references matter.

### Resolution behavior

At runtime, referenced assemblies are loaded through `AssemblyLoadContext`. ScriptMCP adds resolution logic so assemblies can still be found even when they are not in default probing paths.

## Examples

### Example: `#r`

Given a DLL that contains:

```csharp
namespace MathLib;

public static class Calculator
{
    public static double CircleArea(double r) => Math.PI * r * r;
}
```

You can write:

```csharp
#r "C:/libs/MathLib.dll"

Console.Write(MathLib.Calculator.CircleArea(5).ToString("F2"));
```

### Example: `#load`

`helper.csx`:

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

Script:

```csharp
#load "C:/helpers/helper.csx"

Console.WriteLine(FormatHelper.Banner("Hello!"));
```

### Example: combining both

```csharp
#r "C:/libs/DemoLib.dll"
#load "C:/helpers/FormatHelper.csx"

var greeting = DemoLib.MathHelper.Greet("ScriptMCP");
Console.WriteLine(FormatHelper.Banner(greeting));
```

## Common Pitfalls

- Placing directives after normal code
- Trying to use `#r "nuget: ..."`
- Putting top-level statements inside loaded files
- Building script-to-script interaction through DLL export when `ScriptMCP.Call()` is the better fit

## Related Pages

- [[Scripting Environment]]
- [[Inter-Script Communication]]
- [[Script Lifecycle]]
- [[How ScriptMCP Works]]

## Next Steps

- Read [[Scripting Environment]] for the broader runtime and parameter model.
- Read [[Inter-Script Communication]] if you are deciding between directives and direct script calls.
- Read [[Script Lifecycle]] if your directive-based scripts also need import/export and long-term reuse.
