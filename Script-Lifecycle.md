# Script Lifecycle

This page explains how scripts move through ScriptMCP from creation to reuse. It covers creation, storage, inspection, updating, deletion, import/export, compilation, and search.

## What This Covers

- How scripts are created and stored
- How scripts are inspected and updated
- How scripts are exported to files and loaded back in
- How compiled DLL export fits into the lifecycle
- How stored scripts are reused and searched

## Why It Matters

ScriptMCP is valuable because scripts are durable and reusable. Once you understand the lifecycle, it becomes clear that ScriptMCP is not just about generating code. It is about building and maintaining a persistent toolbelt the agent can grow over time.

## How It Works

The core lifecycle looks like this:

1. Create or load a script into the active database
2. Compile and validate it if it is a `code` script
3. Store its metadata, body, and compiled assembly
4. Inspect or execute it later
5. Update, export, re-import, or compile it to a DLL when needed
6. Delete it when it is no longer useful

## Key Concepts

### Creation

Scripts enter the system through:

- `create_script`
- `load_script`

For `code` scripts, compilation happens at creation time. If compilation fails, the script is not stored.

### Inspection

Scripts can be inspected with:

- `inspect_script`

Inspection is important because the agent should confirm a script’s purpose, type, and parameters before using it when the match is not already clear.

### Updating

Scripts can be changed with:

- `update_script`

Some updates trigger recompilation automatically, especially when they affect execution such as `body`, `parameters`, or `script_type`.

### Execution

Stored scripts can be executed with:

- `call_script` for in-process execution
- `call_process` for subprocess execution

### Export and import

Scripts can move between the database and disk:

- `export_script` writes source to a file
- `load_script` reads source from a file and creates or updates a stored script

### Compilation to DLL

Code scripts can also be compiled and exported as DLL files with:

- `compile_script`

### Search and reuse

Stored scripts can be rediscovered with:

- `list_scripts`
- `search_scripts`

This is what turns the database into a long-lived toolbox instead of a pile of forgotten scripts.

## Examples

### Example: create, inspect, and reuse

```text
You:    create a script called greet that takes a name parameter and prints a greeting
Agent:  Script 'greet' created successfully.

You:    inspect greet
Agent:  (shows type, description, parameters, and metadata)

You:    say hello to Alice
Agent:  Hello, Alice! Welcome to ScriptMCP.
```

### Example: export, edit, and reload

```text
You:    export the greet script
Agent:  Script 'greet' exported to 'greet.cs'.

You:    load the script from C:\work\greet.cs
Agent:  Script 'greet' updated from file.
```

### Example: compile to DLL

```text
You:    compile the math_helpers script to a DLL
Agent:  Script 'math_helpers' compiled and exported to 'math_helpers.dll'.
```

## Common Pitfalls

- Assuming failed code scripts are stored even when compilation fails
- Updating execution-related fields without realizing recompilation will happen
- Forgetting that load/export workflows are part of the lifecycle too
- Searching manually in prose when `list_scripts` or `search_scripts` should be used

## Related Pages

- [[How ScriptMCP Works]]
- [[Import and Export]]
- [[MCP Tools Overview]]
- [[Script Types]]

## Next Steps

- Read [[Import and Export]] for deeper file-based workflows.
- Read [[Script Types]] for the behavior differences between `code` and `instructions`.
- Read [[MCP Tools Overview]] for the exact tool categories that support the lifecycle.
