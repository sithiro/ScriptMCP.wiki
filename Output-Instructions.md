# Output Instructions

Output instructions tell the agent how to format or present a script result. This page explains how output instructions are attached to script output, how the agent should apply them, and why token preservation matters.

## What This Covers

- what output instructions are
- how they are set
- how they are emitted and consumed
- exact-output behavior
- formatting and chaining patterns

## Why It Matters

Script output and agent presentation are not always the same thing. Output instructions let scripts stay focused on generating data while telling the agent how that data should be rendered, summarized, preserved exactly, or chained into another workflow.

## How It Works

The basic model is:

1. A script writes raw output to stdout.
2. Output instructions may be attached as metadata.
3. The agent reads the instructions.
4. The agent presents the result according to those instructions.
5. The `[Output Instructions]` marker itself is not shown to the user.

## Key Concepts

### Setting output instructions

Output instructions can be stored as part of script metadata during creation or update.

Example:

```text
outputInstructions: "Present the result as a markdown table with columns: Symbol, Price, Change"
```

### Exact-output behavior

Some scripts need the agent to preserve the output exactly.

Example:

```text
outputInstructions: "Return exactly the script output with no added or removed text. Do not wrap, label, summarize, explain, prefix, suffix, restate, or otherwise modify the output."
```

This is especially important when the script output itself is the contract.

### Formatting behavior

Output instructions can ask the agent to:

- present as a table
- summarize findings
- render in ASCII
- highlight fields
- transform raw data into a user-facing format

### Chaining behavior

Output instructions can also describe a follow-on workflow:

```text
outputInstructions: "Call usd_to_eur with the dollar amount, then present both prices"
```

### Programmatic emission

Scripts can also emit output instructions directly:

```csharp
var data = FetchData();
Console.Write(data);
Console.Write("\n[Output Instructions]: Render as a markdown table with headers highlighted");
```

## Examples

### Format as table

```text
outputInstructions: "Present as a markdown table"
```

### Return exactly

```text
outputInstructions: "Return exactly the script output with no added or removed text."
```

### Summarize

```text
outputInstructions: "Summarize the key findings in 3 bullet points"
```

### Chain to another script

```text
outputInstructions: "Call usd_to_eur with the dollar amount, then present both prices"
```

## Common Pitfalls

- Treating output instructions like ordinary user-visible output
- Forgetting that exact-output instructions should suppress extra commentary
- Using output instructions for behavior that really belongs in the script itself
- Overloading one script with both data generation and complicated formatting logic when the agent can present it

## Related Pages

- [[Inter-Script Communication]]
- [[Script Types]]
- [[How ScriptMCP Works]]
- [[Terminal and Token-Free Output]]

## Next Steps

- Read [[Inter-Script Communication]] if you are using output instructions to trigger chained workflows.
- Read [[Script Types]] if you are deciding whether presentation logic belongs in code or in agent-facing instructions.
- Read [[Terminal and Token-Free Output]] if you want output delivered somewhere other than the chat.
