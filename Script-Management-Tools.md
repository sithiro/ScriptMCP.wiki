# Script Management Tools

This page documents the ScriptMCP tools used to create, inspect, update, delete, import, export, compile, search, and list stored scripts.

## Overview

Script management tools define the script lifecycle. They are the core tools behind building a persistent reusable script library rather than a one-shot code generation workflow.

## Commands or Tools

### `list_scripts`

Lists all registered script names as a comma-delimited string.

Parameters:

- none

### `create_script`

Creates a new script. Code scripts compile via Roslyn before storage.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `name` | `string` | yes | | Script name |
| `description` | `string` | yes | | What the script does |
| `parameters` | `string` | yes | | JSON parameter array |
| `body` | `string` | yes | | C# source or instructions text |
| `functionType` | `string` | no | `"instructions"` | `"code"` or `"instructions"` |
| `outputInstructions` | `string` | no | `""` | Presentation guidance |

### `inspect_script`

Returns script metadata. Set `fullInspection=true` to include source and compiled status.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `name` | `string` | yes | | Script name |
| `fullInspection` | `bool` | no | `false` | Include source and compiled status |

### `update_script`

Updates one stored field on an existing script.

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `name` | `string` | yes | Script to update |
| `field` | `string` | yes | Field to change |
| `value` | `string` | yes | New field value |

Supported fields:

- `name`
- `description`
- `parameters`
- `script_type`
- `body`
- `output_instructions`
- `dependencies`

### `delete_script`

Deletes a stored script.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `name` | `string` | yes | | Script to delete |
| `forced` | `bool` | no | `false` | Force delete even if depended on |

### `load_script`

Loads script source from a local file and creates or updates the stored script.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `path` | `string` | yes | | Path to source file |
| `name` | `string` | no | file name | Stored script name |
| `description` | `string` | no | preserve | Description |
| `parameters` | `string` | no | preserve | JSON parameters |
| `scriptType` | `string` | no | preserve | `"code"` or `"instructions"` |
| `outputInstructions` | `string` | no | preserve | Output instructions |

### `export_script`

Exports stored source to a local file.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `name` | `string` | yes | | Script to export |
| `path` | `string` | no | `<name>.cs` or `.txt` | Destination path |

### `compile_script`

Recompiles a code script and exports its assembly as a DLL.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `name` | `string` | yes | | Script to compile |
| `path` | `string` | no | `<name>.dll` | DLL destination path |

### `search_scripts`

Searches stored scripts for a text string or regex pattern.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `query` | `string` | yes | | Text or regex pattern |
| `searchIn` | `string` | no | `"source"` | Field to search |
| `regex` | `bool` | no | `false` | Case-insensitive regex |

## Parameters / Options

Important behavior:

- `code` scripts compile before storage
- source-affecting updates recompile automatically
- failed compilation prevents persistence
- `search_scripts` is for explicit search use, not normal tool selection flow

## Behavior Notes

- `inspect_script` is a gating step when the agent is not already certain of a script’s purpose
- `load_script` and `export_script` make file-based authoring practical
- `compile_script` is specifically for code scripts
- `update_script` changes one field at a time by design

## Examples

### Create and inspect

```text
You:    create a script called greet that takes a name parameter and prints a greeting
Agent:  Script 'greet' created successfully.

You:    inspect greet
Agent:  (returns metadata and parameters)
```

### Export and reload

```text
You:    export the greet script
Agent:  Script 'greet' exported to 'greet.cs'.

You:    load the script from C:\work\greet.cs
Agent:  Script 'greet' updated from file.
```

## Related Pages

- [[Script Lifecycle]]
- [[Import and Export]]
- [[Script Types]]
- [[MCP Tools Overview]]

## Next Steps

- Read [[Import and Export]] for the file-based workflow around `load_script`, `export_script`, and `compile_script`.
- Read [[Script Lifecycle]] for the conceptual model behind these tools.
- Read [[Execution Tools]] once you want to run the scripts you have created.
