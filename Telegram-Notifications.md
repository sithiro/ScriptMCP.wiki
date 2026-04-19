# Telegram Notifications

ScriptMCP can deliver script output to a Telegram channel — independently of (or in addition to) writing it to a file. This works for one-off executions, scheduled tasks, and direct CLI invocations.

## Configuration

Telegram delivery requires a `telegram.json` config file containing a bot token and a chat ID:

```json
{
  "botToken": "123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11",
  "chatId": "-1001234567890"
}
```

By default, ScriptMCP looks for `telegram.json` **beside the active database** (e.g. `C:\Users\<you>\AppData\Local\ScriptMCP\telegram.json`). You can also point at a custom path each time you invoke Telegram delivery.

### Getting a Bot Token and Chat ID

1. Create a bot via [@BotFather](https://t.me/BotFather) on Telegram and copy the token it returns.
2. Add the bot to the channel/group where you want notifications delivered.
3. Get the chat ID — for groups/channels this is typically a negative number. The Telegram Bot API and several public utilities can help you discover it.

## How It Works

- Telegram delivery is independent of file output — it works alongside any `--exec*` mode.
- Messages longer than 4096 characters (Telegram's per-message limit) are split into chunks automatically.
- If `telegram.json` is missing or the Telegram API call fails, ScriptMCP writes a warning to `stderr` but **does not fail the run**. Script execution and file output proceed normally.

## Usage

There are three ways to send script output to Telegram, depending on whether you're scheduling, doing a one-off run from the agent, or invoking the CLI directly.

### 1. Scheduled Tasks — `create_scheduled_task`

Pass the `telegram` parameter when creating a scheduled task. Every execution of the task will deliver its output to Telegram.

```
> Schedule get_btc_price every 5 minutes and send the output to Telegram
```

Parameter values:
- `telegram: "true"` — use the default `telegram.json` beside the database
- `telegram: "<path>"` — use a custom path to a `telegram.json` file

For notification-only tasks (no file output), combine `telegram` with `no_file: true`. This uses `--exec` instead of `--exec-out` so nothing is persisted to disk.

```
> Schedule get_btc_price every 5 minutes, send to Telegram only, no file output
```

### 2. One-Off Execution — `call_process`

For a single execution where you want the output delivered to Telegram (without scheduling), use `call_process` with the `telegram` parameter.

```
> Run get_btc_price out-of-process and send the result to Telegram
```

Parameter values:
- `telegram: "true"` — use the default `telegram.json` beside the database
- `telegram: "<path>"` — use a custom path to a `telegram.json` file

`call_process` also supports the same `output_mode` choices (`Default`, `WriteNew`, `WriteAppend`, `WriteRewrite`), so you can deliver to Telegram and write to a file in the same call.

### 3. Direct CLI — `--telegram`

You can invoke the CLI directly with `--telegram [filepath]`. It works with any `--exec*` mode.

```bash
# Send output to Telegram (uses default telegram.json beside the database)
scriptmcp --exec get_btc_price --telegram

# Send output to Telegram with a custom config path
scriptmcp --exec get_btc_price --telegram C:\config\telegram.json

# Combine with file output (rewrite mode)
scriptmcp --exec-out-rewrite get_btc_price --telegram

# Combine with append mode for a running log
scriptmcp --exec-out-append get_btc_price --telegram
```

## Choosing the Right Approach

| You want… | Use |
|-----------|-----|
| Recurring delivery on a schedule | `create_scheduled_task` with `telegram` |
| One-off agent-driven send | `call_process` with `telegram` |
| Manual command line / scripts in shell | `scriptmcp --exec* --telegram` |

## Behavior Notes

- **Non-fatal failures**: a missing or invalid `telegram.json`, an unreachable Telegram API, or an API error all produce a warning on `stderr` and let the underlying script run continue. Use this when you want Telegram as a *best-effort notification*, not a hard dependency.
- **Independent of file output**: enabling `--telegram` (or the `telegram` parameter on tools) does not change which file is written. To suppress file output entirely on a scheduled task, also pass `no_file: true`.
- **Long output**: anything beyond 4096 characters is automatically chunked. Each chunk is sent as a separate Telegram message in order.
