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

Supported terminal modes (Windows only):

- `new_window` opens a brand-new Windows Terminal window for every call
- `named_window` reuses one named ScriptMCP window, adding a new tab for each call
- `new_tab` opens a new tab inside the terminal window where the agent is running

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

### Named window with multiple tabs

You can target a specific named window by mentioning its name in your request. If the window doesn't exist yet it is created; subsequent calls add tabs to it.

```text
You:    show DOW gainers and DOW losers in the dow window
Agent:  (opens a window called "dow" with two tabs, one per script)

You:    show my portfolio in the markets window
Agent:  (opens or reuses a window called "markets")

You:    show AMD, TSLA, and NVDA each in the watchlist window
Agent:  (opens three tabs in the "watchlist" window)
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

### Live streaming display

The built-in `stream` script runs any other script in a continuous loop and refreshes the terminal output at a given interval. This is how you build a live dashboard from any script — the output appears in the terminal and never touches the agent.

```text
You:    stream get_btc_price in a new window, refresh every 3 seconds
Agent:  (opens a new terminal window showing the price, refreshing every 3s)
```

The `stream` script accepts:

- `scriptName` — the script to call on each tick
- `interval` — milliseconds between refreshes (default `2000`)
- any additional parameters are forwarded to the target script

Underneath, `stream` uses `--exec-stream` so output is unbuffered and the terminal stays responsive even between ticks.

## Common Patterns

- watchlist displays in terminal windows
- matrix or report outputs in terminal tabs
- large tables written to files instead of chat
- recurring scheduled outputs written to append or rewrite files
- live price or status dashboards using the `stream` script

## Pitfalls and Limits

- terminal delivery is ideal when the user wants to inspect output directly, but not when the agent needs to reason about the data
- terminal modes are specifically about visible terminal surfaces; file and Telegram workflows solve different delivery problems
- users sometimes expect terminal mode to return output to chat as well, but it is intentionally token-saving

