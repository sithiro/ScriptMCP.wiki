# Scheduling Tools

This page documents the ScriptMCP tools used to create, inspect, read, start, stop, and delete recurring scheduled tasks.

## Overview

Scheduling tools turn stored scripts into recurring automation. They manage task creation, output retrieval, and task lifecycle operations.

## Commands or Tools

### `create_scheduled_task`

Schedules recurring script execution and runs it immediately once on creation.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `function_name` | `string` | yes | | Script to schedule |
| `function_args` | `string` | no | `"{}"` | JSON arguments |
| `interval_minutes` | `int` | yes | | Repeat interval |
| `append` | `bool` | no | `false` | Append to a stable file |
| `rewrite` | `bool` | no | `false` | Overwrite a stable file each run |
| `no_file` | `bool` | no | `false` | Suppress file output |
| `telegram` | `string` | no | `""` | `"true"` or custom `telegram.json` path |

### `read_scheduled_task`

Reads the latest output from a scheduled task.

| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| `function_name` | `string` | yes | Script name |

### `list_scheduled_tasks`

Lists ScriptMCP scheduled tasks.

Parameters:

- none

### `start_scheduled_task`

Enables and starts a scheduled task.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `function_name` | `string` | yes | | Script name |
| `interval_minutes` | `int` | no | `1` | Interval to identify the task |

### `stop_scheduled_task`

Disables a scheduled task.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `function_name` | `string` | yes | | Script name |
| `interval_minutes` | `int` | no | `1` | Interval to identify the task |

### `delete_scheduled_task`

Deletes a scheduled task.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `function_name` | `string` | yes | | Script name |
| `interval_minutes` | `int` | no | `1` | Interval to identify the task |

## Parameters / Options

Important output behavior:

- `append: true` appends to one stable file
- `rewrite: true` overwrites one stable file each run
- `no_file: true` suppresses file persistence
- `telegram` can be used with or without file output

## Behavior Notes

- tasks run immediately once after creation
- Windows and Linux/macOS use different scheduler backends
- `start_scheduled_task` and `stop_scheduled_task` are more meaningful on Windows than on cron-based platforms

## Examples

### Create a scheduled task

```text
You:    schedule get_btc_price every 5 minutes
Agent:  Scheduled task created and started.
```

### Read latest output

```text
You:    show me the latest output from get_btc_price
Agent:  (returns append-mode output or the latest timestamped output)
```

### Stop and delete

```text
You:    stop the get_btc_price task
Agent:  Scheduled task stopped.

You:    delete the get_btc_price task
Agent:  Scheduled task deleted.
```

## Related Pages

- [[Scheduling]]
- [[Telegram Notifications]]
- [[CLI Reference]]
- [[MCP Tools Overview]]

## Next Steps

- Read [[Scheduling]] for the operational and workflow view of recurring execution.
- Read [[Telegram Notifications]] if your scheduled tasks should also send remote alerts.
- Read [[CLI Reference]] if you want the direct file-output equivalents outside MCP.
