# MCP Tools Reference

ScriptMCP exposes 21 MCP tools organized into four categories.

## Script Management (8 tools)

### `list_scripts`
Lists all registered script names as a comma-delimited string. No parameters.

### `create_script`
Creates a new script. Code scripts are compiled via Roslyn before storage.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | yes | | Script name |
| `description` | string | yes | | What the script does |
| `parameters` | string | yes | | JSON array of parameters |
| `body` | string | yes | | C# source or plain English instructions |
| `functionType` | string | no | `"instructions"` | `"code"` or `"instructions"` |
| `outputInstructions` | string | no | `""` | How to present output |

### `inspect_script`
Returns script metadata. Set `fullInspection=true` to include source code.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | yes | | Script name |
| `fullInspection` | bool | no | `false` | Include source and compiled status |

### `update_script`
Updates one field on an existing script. Source-affecting changes recompile automatically.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | yes | Script to update |
| `field` | string | yes | Field to change |
| `value` | string | yes | New value |

Supported fields: `name`, `description`, `parameters`, `script_type`, `body`, `output_instructions`, `dependencies`.

### `delete_script`
Removes a script from the database.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | yes | | Script to delete |
| `forced` | bool | no | `false` | Force delete even if other scripts depend on it |

### `load_script`
Loads script source from a local file. Creates new or updates existing.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `path` | string | yes | | Path to source file |
| `name` | string | no | file name | Script name |
| `description` | string | no | _(preserve)_ | Description |
| `parameters` | string | no | _(preserve)_ | JSON parameters array |
| `scriptType` | string | no | _(preserve)_ | `"code"` or `"instructions"` |
| `outputInstructions` | string | no | _(preserve)_ | Output formatting instructions |

### `export_script`
Exports stored source to a local file.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | yes | | Script to export |
| `path` | string | no | `<name>.csx`/`.txt` | Destination path |

### `compile_script`
Recompiles a code script and exports the assembly as a DLL.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | yes | | Script to compile |
| `path` | string | no | `<name>.dll` | DLL destination path |

---

## Script Execution (2 tools)

### `call_script`
Executes a script in-process (synchronous).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | yes | | Script to call |
| `arguments` | string | no | `"{}"` | JSON arguments |

### `call_process`
Executes a script as a subprocess.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | string | yes | | Script to call |
| `arguments` | string | no | `"{}"` | JSON arguments |
| `output_mode` | string | no | `"Default"` | `"Default"`, `"WriteNew"`, `"WriteAppend"`, or `"WriteRewrite"` |
| `telegram` | string | no | `""` | `"true"` to use default `telegram.json` beside the database, or a custom path to `telegram.json`. See [Telegram Notifications](Telegram-Notifications.md). |
| `terminal` | string | no | `""` | Open output in a visible Windows Terminal instead of capturing it. See the terminal mode notes below. Leave empty for headless execution. |

Terminal modes for `call_process`:

- `"window"` — open a new Windows Terminal window for every call
- `"tabs"` — reuse one named Windows Terminal window and add tabs to it
- `"self"` — open a new tab in the current agent Windows Terminal window

---

## Database Management (4 tools)

### `get_database`
Returns the active database path. No parameters.

### `set_database`
Switches the active database.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `path` | string | no | _(default db)_ | Database path or filename |
| `create` | bool | no | `false` | Create if not exists |

### `delete_database`
Deletes a database file. Two-step confirmation required.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `path` | string | yes | | Database to delete |
| `confirm` | bool | no | `false` | Set true after user confirms |

### `search_scripts`
Searches stored scripts for a text string or regex pattern. Returns each match prefixed with the script name.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | string | yes | | Text or regex pattern to search for |
| `searchIn` | string | no | `"source"` | Field to search: `source`, `name`, `description`, `parameters`, `scripttype`, `codeformat`, `outputinstructions`, `dependson`, `externalrefs`, `all` |
| `regex` | bool | no | `false` | Treat query as case-insensitive regex |

Source searches return `scriptname: matching line` (line by line). Metadata searches return `scriptname [fieldname]: value`.

---

## Scheduling (5 tools)

### `create_scheduled_task`
Schedules recurring script execution. Runs immediately on creation.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `function_name` | string | yes | | Script to schedule |
| `function_args` | string | no | `"{}"` | JSON arguments |
| `interval_minutes` | int | yes | | Repeat interval |
| `append` | bool | no | `false` | Append to single `<script>.txt` file instead of timestamped files (`--exec-out-append`) |
| `rewrite` | bool | no | `false` | Overwrite single `<script>.txt` file each run (`--exec-out-rewrite`); takes precedence over `append` |
| `no_file` | bool | no | `false` | Suppress file output entirely (uses `--exec` instead of `--exec-out`); useful with `telegram` for notification-only tasks |
| `telegram` | string | no | `""` | `"true"` to use default `telegram.json` beside the database, or a custom path to `telegram.json`. See [Telegram Notifications](Telegram-Notifications.md). |

### `read_scheduled_task`
Reads the latest output from a scheduled task.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `function_name` | string | yes | Script name |

### `list_scheduled_tasks`
Lists all ScriptMCP scheduled tasks. No parameters.

### `start_scheduled_task`
Enables and runs a scheduled task (Windows only).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `function_name` | string | yes | | Script name |
| `interval_minutes` | int | no | `1` | Interval to identify the task |

### `stop_scheduled_task`
Disables a scheduled task (Windows only).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `function_name` | string | yes | | Script name |
| `interval_minutes` | int | no | `1` | Interval to identify the task |

### `delete_scheduled_task`
Removes a scheduled task.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `function_name` | string | yes | | Script name |
| `interval_minutes` | int | no | `1` | Interval to identify the task |
