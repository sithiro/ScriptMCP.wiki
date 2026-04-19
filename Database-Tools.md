# Database Tools

This page documents the ScriptMCP tools used to inspect, switch, delete, and search within the active database context.

## Overview

Database tools control which SQLite database ScriptMCP is currently using and how scripts are discovered inside that database.

## Commands or Tools

### `get_database`

Returns the path of the currently active database.

Parameters:

- none

### `set_database`

Switches the active database.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `path` | `string` | no | default DB | Database path or filename |
| `create` | `bool` | no | `false` | Create if missing |

### `delete_database`

Deletes a database file with confirmation flow.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `path` | `string` | yes | | Database to delete |
| `confirm` | `bool` | no | `false` | Confirm deletion |

### `search_scripts`

Searches stored scripts for text or regex matches.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `query` | `string` | yes | | Search text or regex |
| `searchIn` | `string` | no | `"source"` | Field to search |
| `regex` | `bool` | no | `false` | Regex mode |

## Parameters / Options

`searchIn` values include:

- `source`
- `name`
- `description`
- `parameters`
- `scripttype`
- `codeformat`
- `outputinstructions`
- `dependson`
- `externalrefs`
- `all`

## Behavior Notes

- if `set_database` points to a missing database, creation should be explicit
- the default database cannot be deleted
- if the active database is deleted, ScriptMCP switches back to the default database first
- `search_scripts` searches only the active database

## Examples

### Show active database

```text
You:    which database is active?
Agent:  C:\Users\User\AppData\Local\ScriptMCP\scriptmcp.db
```

### Switch databases

```text
You:    switch to work database
Agent:  Switched to work.db
```

### Search inside scripts

```text
You:    search script source for yahoo finance
Agent:  (returns matching script lines)
```

## Related Pages

- [[Database Management]]
- [[Multi-Database Workflows]]
- [[Script Management Tools]]
- [[MCP Tools Overview]]

## Next Steps

- Read [[Database Management]] for the operational meaning of the active database.
- Read [[Multi-Database Workflows]] for project-oriented organization patterns.
- Read [[Script Management Tools]] for the lifecycle tools used inside the active database.
