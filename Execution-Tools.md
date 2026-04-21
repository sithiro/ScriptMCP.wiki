# Execution Tools

This page documents the ScriptMCP tools used to execute stored scripts in-process or out-of-process.

## Overview

Execution tools are how stored scripts actually run. In ScriptMCP, execution is split between synchronous in-process execution and subprocess execution with richer output routing options.

## Commands or Tools

### `call_script`

Executes a stored script in-process.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `name` | `string` | yes | | Script to call |
| `arguments` | `string` | no | `"{}"` | JSON arguments |

### `call_process`

Executes a stored script as a subprocess.

| Parameter | Type | Required | Default | Description |
| --------- | ---- | -------- | ------- | ----------- |
| `name` | `string` | yes | | Script to call |
| `arguments` | `string` | no | `"{}"` | JSON arguments |
| `output_mode` | `string` | no | `"Default"` | `Default`, `WriteNew`, `WriteAppend`, `WriteRewrite` |
| `telegram` | `string` | no | `""` | `"true"` or a custom `telegram.json` path |
| `terminal` | `string` | no | `""` | `new_window`, `named_window`, `new_tab`, or empty (Windows only) |

## Parameters / Options

Terminal modes for `call_process` (Windows only):

- `"new_window"` opens a new terminal window for every call
- `"named_window"` reuses one named terminal window and adds a tab for each call
- `"new_tab"` opens a new tab in the terminal window where the agent is running

Output modes for `call_process`:

- `Default`
- `WriteNew`
- `WriteAppend`
- `WriteRewrite`

## Behavior Notes

- `call_script` is the direct synchronous in-process execution path
- `call_process` is the subprocess path and supports terminal output, file output, and Telegram delivery
- use `call_process` when output should go somewhere other than the agent chat

## Examples

### In-process execution

```text
You:    run get_time
Agent:  10:07:39 pm
```

### Subprocess execution with terminal delivery

```text
You:    show me my watchlist in a new tab
Agent:  (runs the script via `call_process` and opens a terminal tab)
```

### Subprocess execution with file output

```text
You:    run get_btc_price and save it to a new output file
Agent:  (executes with `WriteNew`)
```

