# Import and Export

ScriptMCP supports moving scripts between the database and local files, and it can also compile stored code scripts into DLLs. This page explains how import/export workflows fit into long-term script maintenance.

## What This Feature Does

Import/export workflows let you:

- author scripts in your editor and load them into ScriptMCP
- export stored scripts back to source files
- round-trip scripts between database and disk
- compile stored code scripts into DLL files

## When to Use It

Use import/export when:

- you prefer editing source in a normal editor
- you want scripts under version control
- you want to move scripts between databases or machines
- you want to compile a code script into a DLL

## How It Works

The main lifecycle tools are:

- `load_script`
- `export_script`
- `compile_script`

`load_script` reads source from a file and creates or updates the stored script.

`export_script` writes stored source back to a local file.

`compile_script` recompiles the stored code script and exports the resulting assembly to a DLL file.

## Main Commands or Tools

- `load_script`
- `export_script`
- `compile_script`

## Examples

### Export a stored script

```text
You:    export the greet script
Agent:  Script 'greet' exported to 'greet.cs'.
```

### Load a file into ScriptMCP

```text
You:    load the script from C:\work\weather.cs
Agent:  Script 'weather' loaded and created.
```

### Reload after editing

```text
You:    I changed C:\work\weather.cs, reload it
Agent:  Script 'weather' updated from file.
```

### Compile to DLL

```text
You:    compile the math_helpers script to a DLL
Agent:  Script 'math_helpers' compiled and exported to 'math_helpers.dll'.
```

## Common Patterns

- export to source control
- edit locally, then reload
- export from one database and load into another
- compile reusable helper code into DLLs when appropriate

## Pitfalls and Limits

- only `code` scripts can be compiled to DLLs
- source-affecting updates can trigger recompilation and fail if the code no longer compiles
- not every cross-script reuse problem should be solved through DLL export; sometimes `ScriptMCP.Call`, `ScriptMCP.Proc`, or `#load` are better fits

## Related Pages

- [[Script Lifecycle]]
- [[Database Management]]
- [[Directives]]
- [[Inter-Script Communication]]

## Next Steps

- Read [[Script Lifecycle]] for the bigger picture of how import/export fits into script maintenance.
- Read [[Database Management]] if your goal is to move scripts across project databases.
- Read [[Directives]] if exported or compiled artifacts will be referenced from other scripts.
