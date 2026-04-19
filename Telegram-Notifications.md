# Telegram Notifications

ScriptMCP can deliver script output to Telegram for one-off executions, scheduled tasks, and direct CLI usage. This page explains how Telegram delivery works, when to use it, and how it relates to file output and token-saving workflows.

## What This Feature Does

Telegram delivery sends script output to a Telegram chat or channel using a configured bot. It works independently of file output, so the same execution can write to disk, send to Telegram, or do both.

## When to Use It

Use Telegram delivery when:

- you want automation results pushed to you instead of pulled manually
- the output is useful outside the agent chat
- you want alerts or recurring notifications from scheduled scripts
- you want one-off execution results delivered without keeping a terminal open

## How It Works

ScriptMCP looks for a `telegram.json` configuration file containing a bot token and chat ID.

Example:

```json
{
  "botToken": "123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11",
  "chatId": "-1001234567890"
}
```

By default, ScriptMCP looks for `telegram.json` beside the active database. You can also pass a custom path per invocation.

Important behavior:

- Telegram delivery is independent of file output
- long messages are automatically split into chunks
- Telegram failure writes a warning to `stderr` but does not fail the underlying script run

## Main Commands or Tools

- `create_scheduled_task` with `telegram`
- `call_process` with `telegram`
- CLI `--telegram`

## Examples

### Scheduled task delivery

```text
You:    schedule get_btc_price every 5 minutes and send the output to Telegram
Agent:  Scheduled task created and started.
```

Useful parameter values:

- `telegram: "true"` uses the default `telegram.json`
- `telegram: "<path>"` uses a custom config path

For notification-only tasks:

- combine `telegram` with `no_file: true`

### One-off agent-driven send

```text
You:    run get_btc_price out-of-process and send the result to Telegram
Agent:  (runs the script and delivers the result to Telegram)
```

### Direct CLI use

```bash
scriptmcp --exec get_btc_price --telegram
scriptmcp --exec get_btc_price --telegram C:\config\telegram.json
scriptmcp --exec-out-rewrite get_btc_price --telegram
scriptmcp --exec-out-append get_btc_price --telegram
```

## Common Patterns

- scheduled alerts with `create_scheduled_task`
- one-off remote delivery with `call_process`
- Telegram plus file persistence for an audit trail
- Telegram-only scheduled notifications with `no_file: true`

## Pitfalls and Limits

- missing `telegram.json` does not stop script execution, so delivery failures can be easy to miss
- Telegram is best-effort unless you explicitly monitor warnings
- long output is chunked, which can affect readability for table-heavy data
- Telegram delivery is not a replacement for terminal mode when the user wants live local viewing

## Related Pages

- [[Terminal and Token-Free Output]]
- [[Scheduling]]
- [[CLI Reference]]
- [[How ScriptMCP Works]]

## Next Steps

- Read [[Scheduling]] if you want recurring Telegram notifications.
- Read [[Terminal and Token-Free Output]] if the destination should be local terminal surfaces instead of Telegram.
- Read [[CLI Reference]] if you want the exact CLI combinations for output persistence and Telegram.
