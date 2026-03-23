# Output Instructions

Output instructions tell the AI how to format or present a script's result to the user.

## Setting Output Instructions

Output instructions are set during script creation or update:

```
create_script(
  name: "get_stock_price",
  ...
  outputInstructions: "Present the result as a markdown table with columns: Symbol, Price, Change"
)
```

## How They Work

1. Script outputs its raw data to stdout
2. Output instructions are appended as metadata: `[Output Instructions]: ...`
3. AI reads the instructions and formats the output accordingly
4. The `[Output Instructions]` marker is **never shown** to the user

## Examples

### Format as Table

```
outputInstructions: "Present as a markdown table"
```

### Return Exactly

```
outputInstructions: "Return exactly the script output with no added or removed text. Do not wrap, label, summarize, explain, prefix, suffix, restate, or otherwise modify the output."
```

### Summarize

```
outputInstructions: "Summarize the key findings in 3 bullet points"
```

### Chain to Another Script

```
outputInstructions: "Call usd_to_eur with the dollar amount, then present both prices"
```

### Render as ASCII

```
outputInstructions: "Display inside an ASCII box with a title"
```

## Embedding Instructions in Code

Scripts can also emit output instructions programmatically:

```csharp
var data = FetchData();
Console.Write(data);
Console.Write("\n[Output Instructions]: Render as a markdown table with headers highlighted");
```

This is useful for script chaining — see [[Inter-Script Communication]].

## Token Preservation Rule

If a script has output instructions, the AI must:

- Follow the instructions exactly
- Preserve the designated output content as strictly as the instructions allow
- **Not** wrap, label, summarize, explain, prefix, suffix, restate, or otherwise modify the output unless the instructions require it

## During Inspection

When viewing a script via `inspect_script`, output instructions are shown as part of the script's metadata — they are not hidden in this context.
