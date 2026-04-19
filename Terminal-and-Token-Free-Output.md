# Terminal and Token-Free Output

ScriptMCP can send output directly to terminal windows, terminal tabs, files, or other non-chat destinations so the model does not need to consume large results. This page explains when token-free output is useful and how terminal delivery modes work.

## What This Feature Does

Token-free output lets ScriptMCP deliver results without sending the full data back through the agent conversation. This is especially useful for large watchlists, matrices, reports, logs, and other outputs the user wants to see directly rather than have the model parse.

## When to Use It

Use token-free output when:

- the user wants to see data, not have the agent reason over it
- the output is large and would waste tokens in chat
- the result belongs in a terminal window or file
- the user wants side-by-side terminal tabs or multiple parallel displays

## How It Works

The main tool for terminal delivery is `call_process` with its `terminal` parameter.

Supported terminal modes:

- `window` opens a brand-new Windows Terminal window
- `tabs` reuses a named ScriptMCP terminal window and adds tabs
- `self` opens a new tab in the current agent terminal window

When terminal mode is enabled, the output is displayed in the terminal target and is not returned to the agent as chat content.

Token-free delivery also includes output to files or Telegram, depending on the workflow.

## Main Commands or Tools

- `call_process` with `terminal`
- `call_process` with `output_mode`
- CLI `--exec-out`, `--exec-out-append`, `--exec-out-rewrite`
- `create_scheduled_task` for recurring file output

## Examples

### New terminal window

```text
You:    show me my tech watchlist in a new window
Agent:  (opens a new Windows Terminal window with the output)
```

### New tabs in a shared ScriptMCP terminal window

```text
You:    show AMD, TSLA, and ABTC each in a new tab
Agent:  (opens three tabs in the ScriptMCP window)
```

### New tab in the current terminal

```text
You:    show the correlation matrix in my terminal tab
Agent:  (opens a new tab in the current agent terminal)
```

### File output mode

```text
You:    run get_btc_price and save each result to a new output file
Agent:  (executes with timestamped file output)
```

## Common Patterns

- watchlist displays in terminal windows
- matrix or report outputs in terminal tabs
- large tables written to files instead of chat
- recurring scheduled outputs written to append or rewrite files

## Pitfalls and Limits

- terminal delivery is ideal when the user wants to inspect output directly, but not when the agent needs to reason about the data
- terminal modes are specifically about visible terminal surfaces; file and Telegram workflows solve different delivery problems
- users sometimes expect terminal mode to return output to chat as well, but it is intentionally token-saving

## Related Pages

- [[Telegram Notifications]]
- [[Scheduling]]
- [[CLI Reference]]
- [[How ScriptMCP Works]]

## Next Steps

- Read [[Telegram Notifications]] if output should be pushed remotely rather than shown locally.
- Read [[Scheduling]] if token-free output should happen on a recurring basis.
- Read [[CLI Reference]] if you want the direct command-line versions of the output modes.
