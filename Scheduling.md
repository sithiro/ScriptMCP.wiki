# Scheduling

ScriptMCP can schedule scripts to run at recurring intervals using the operating system’s scheduler. This page explains how recurring execution works, how output is stored, how tasks are managed, and how scheduling differs across platforms.

## What This Feature Does

Scheduling lets you turn a reusable ScriptMCP script into recurring automation. A task can run on a fixed interval, persist output to files, append to a stable log, rewrite a single stable file, and optionally deliver notifications to Telegram.

## When to Use It

Use scheduling when:

- a script should run repeatedly without manual prompting
- you want recurring monitoring, checks, reports, or alerts
- you want output written to stable files over time
- you want ScriptMCP to behave more like a lightweight automation runtime

## How It Works

Scheduling is backed by the host OS:

| Platform | Backend | Task Format |
| -------- | ------- | ----------- |
| Windows | Task Scheduler (`schtasks`) | `\ScriptMCP\<script> (<interval>m)` |
| Linux/macOS | `cron` | entries tagged `# ScriptMCP:<function_name>` |

When you create a scheduled task:

1. ScriptMCP registers the task with the OS scheduler
2. the task is run immediately once after creation
3. future runs happen at the configured interval
4. output is written according to the chosen persistence mode

## Main Commands or Tools

- `create_scheduled_task`
- `read_scheduled_task`
- `list_scheduled_tasks`
- `start_scheduled_task`
- `stop_scheduled_task`
- `delete_scheduled_task`

## Examples

### Create a recurring task

```text
You:    schedule get_btc_price to run every 5 minutes
Agent:  Scheduled task created and started.
```

### Create a task with arguments

```text
You:    schedule get_stock_price with symbol AAPL every 10 minutes
Agent:  Scheduled task created and started.
```

Underlying task arguments would look like:

```json
{"function_name":"get_stock_price","function_args":"{\"symbol\":\"AAPL\"}","interval_minutes":10}
```

### Append mode

By default, each run creates a timestamped file. With `append: true`, all runs append to a single stable file.

```text
You:    schedule get_btc_price every 5 minutes in append mode
Agent:  Scheduled task created and started.
```

### Telegram delivery

```text
You:    schedule get_btc_price every 5 minutes and send the output to Telegram
Agent:  Scheduled task created and started.
```

## Common Patterns

- timestamped output for audit/history
- append mode for rolling logs
- rewrite mode for “latest result only” dashboards
- Telegram plus scheduling for alerts
- test scripts in a test database before scheduling production versions

## Pitfalls and Limits

- Windows supports start/stop directly; Linux/macOS cron workflows are more create/delete oriented
- append, rewrite, and timestamped output modes have different operational tradeoffs
- if the active database changes later, scheduled tasks may not reflect the database you expected unless created deliberately in the right context
- Telegram is optional and best-effort, not a hard execution dependency

## Related Pages

- [[Telegram Notifications]]
- [[Database Management]]
- [[CLI Reference]]
- [[How ScriptMCP Works]]

## Next Steps

- Read [[Telegram Notifications]] if you want scheduled results pushed to a Telegram channel.
- Read [[Database Management]] if you want to isolate scheduled scripts by project or environment.
- Read [[CLI Reference]] if you want the direct CLI equivalents of scheduled output modes.
