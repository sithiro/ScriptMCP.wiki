# Limits and Gotchas

This page documents important ScriptMCP constraints that are easy to miss. These are not necessarily bugs; many are design boundaries or runtime realities that shape how scripts should be written and used.

## Overview

Understanding the boundaries of ScriptMCP is part of using it effectively. This page collects the non-obvious rules that users repeatedly trip over.

## Commands or Tools

The limits on this page affect many areas, especially:

- `create_script`
- `update_script`
- `call_script`
- `call_process`
- `load_script`
- `compile_script`
- scheduling tools

## Parameters / Options

Relevant constraints often involve:

- `script_type`
- parameter types
- directive usage
- output routing mode
- scheduling platform

## Behavior Notes

- `code` scripts compile before persistence
- the entry point is not async-friendly by default
- NuGet package restore is not available
- `#load` files must use classes or structs rather than bare top-level statements
- terminal delivery intentionally avoids returning data to the agent
- scheduling behavior differs by operating system

## Examples

### Async caveat

Use:

```csharp
var response = client.GetStringAsync(url).GetAwaiter().GetResult();
```

Not:

```csharp
var response = await client.GetStringAsync(url);
```

### NuGet limitation

This will not work:

```csharp
#r "nuget: Newtonsoft.Json"
```

### `#load` structure limitation

This is invalid in a loaded file:

```csharp
string GetGreeting() => "Hello!";
```

Wrap it in a class instead.

## Related Pages

- [[Scripting Environment]]
- [[Directives]]
- [[Troubleshooting]]
- [[FAQ]]

## Next Steps

- Read [[Troubleshooting]] if one of these limits is showing up as a concrete failure.
- Read [[Scripting Environment]] and [[Directives]] for the detailed rules behind these constraints.
