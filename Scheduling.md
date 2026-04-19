# Scheduling

ScriptMCP can schedule scripts to run at recurring intervals using the OS task scheduler.

## Platform Support

| Platform | Backend | Task Format |
|----------|---------|-------------|
| Windows | Task Scheduler (`schtasks`) | `\ScriptMCP\<script> (<interval>m)` |
| Linux/macOS | cron | Entries tagged `# ScriptMCP:<function_name>` |

## Creating a Scheduled Task

```
> Schedule get_btc_price to run every 5 minutes
```

This calls `create_scheduled_task` with:
- `function_name`: `get_btc_price`
- `interval_minutes`: `5`

The task runs **immediately** after creation, then repeats at the specified interval.

### With Arguments

```
> Schedule get_stock_price with symbol AAPL every 10 minutes
```

```json
{"function_name": "get_stock_price", "function_args": "{\"symbol\":\"AAPL\"}", "interval_minutes": 10}
```

### Append Mode

By default, each execution writes to a **timestamped file**:
```
output/get_btc_price_2024-01-15_14-30-00.txt
output/get_btc_price_2024-01-15_14-35-00.txt
```

With `append: true`, all executions append to a **single file**:
```
output/get_btc_price.txt
```

```
> Schedule get_btc_price every 5 minutes in append mode
```

### Telegram Delivery

Pass `telegram: "true"` (default `telegram.json` beside the database) or a custom path to deliver each execution's output to a Telegram channel.

```
> Schedule get_btc_price every 5 minutes and send the output to Telegram
```

For notification-only tasks (no file written), combine with `no_file: true`. See [Telegram Notifications](Telegram-Notifications.md) for full setup and behavior details.

## Managing Tasks

### List Tasks

```
> List my scheduled tasks
```

Shows all ScriptMCP tasks with their script name, interval, and status.

### Read Output

```
> Show me the latest output from get_btc_price
```

Calls `read_scheduled_task` — returns the append-mode file if it exists, otherwise the latest timestamped file.

### Start / Stop (Windows)

```
> Stop the get_btc_price task
> Start the get_btc_price task
```

Windows: disables/enables the task in Task Scheduler.
Linux/macOS: not supported (cron entries are either present or absent).

### Delete

```
> Delete the get_btc_price scheduled task
```

Removes the task entirely from the scheduler.

## Output Directory

Scheduled task output is stored in an `output/` directory alongside the active database:

```
ScriptMCP data directory/
├── scriptmcp.db
└── output/
    ├── get_btc_price.txt           # append mode
    ├── get_time_2024-01-15_14-30-00.txt  # timestamped
    └── get_time_2024-01-15_14-35-00.txt  # timestamped
```

## Example: Price Monitor

```
> Create a script called btc_monitor that fetches the BTC price and formats it with a timestamp
> Schedule btc_monitor every 1 minute in append mode
> (wait a while)
> Show me the btc_monitor output
```

The output file accumulates a price log:
```
2024-01-15 14:30:00 | BTC: $43,250.00
2024-01-15 14:31:00 | BTC: $43,275.50
2024-01-15 14:32:00 | BTC: $43,260.25
```
