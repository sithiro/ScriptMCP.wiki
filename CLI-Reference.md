# CLI Reference

ScriptMCP can be invoked from the command line for direct execution outside MCP. This page documents the command-line surface, output persistence modes, Telegram delivery, and MCP server mode.

## Overview

With no arguments, `scriptmcp` starts as an MCP server using stdio. With execution flags, it can run stored scripts directly and write output to stdout, files, or Telegram.

Basic form:

```bash
scriptmcp [options]
```

## Commands or Tools

The CLI does not use named subcommands. Instead, behavior is selected through arguments:

- `--db <path>`
- `--exec <name> [argsJson]`
- `--exec-out <name> [argsJson]`
- `--exec-out-append <name> [argsJson]`
- `--exec-out-rewrite <name> [argsJson]`
- `--path <filepath>`
- `--telegram [filepath]`

## Parameters / Options

| Argument | Description |
| -------- | ----------- |
| `--db <path>` | Use a specific database instead of the default |
| `--exec <name> [argsJson]` | Execute a script and write to stdout |
| `--exec-out <name> [argsJson]` | Execute and save output to a timestamped file |
| `--exec-out-append <name> [argsJson]` | Execute and append output to a stable file |
| `--exec-out-rewrite <name> [argsJson]` | Execute and overwrite a stable file |
| `--path <filepath>` | Custom output path for `--exec-out*` modes |
| `--telegram [filepath]` | Send output to Telegram using the default or a custom config file |

## Behavior Notes

- with no arguments, `scriptmcp` starts as an MCP server
- if `--db` uses a bare filename, it resolves relative to the default data directory
- `--exec-out` creates timestamped files
- `--exec-out-append` appends to one stable file
- `--exec-out-rewrite` overwrites one stable file each run
- `--telegram` works with any `--exec*` mode

## Examples

### Basic execution

```bash
scriptmcp --exec get_time
scriptmcp --exec get_stock_price '{"symbol":"AAPL"}'
```

### With custom database

```bash
scriptmcp --db "C:\Data\work.db" --exec get_time
scriptmcp --db test.db --exec get_time
```

### Output persistence

```bash
scriptmcp --exec-out get_btc_price
scriptmcp --exec-out-append get_btc_price
scriptmcp --exec-out-rewrite get_btc_price
scriptmcp --exec-out get_btc_price --path C:\Reports\btc.txt
scriptmcp --exec-out-rewrite get_btc_price --path C:\Reports\btc.txt
```

### Telegram delivery

```bash
scriptmcp --exec get_btc_price --telegram
scriptmcp --exec get_btc_price --telegram C:\config\telegram.json
scriptmcp --exec-out-rewrite get_btc_price --telegram
```

### Integration with other shell tools

```bash
scriptmcp --exec get_stock_price '{"symbol":"MSFT"}' | jq .
PRICE=$(scriptmcp --exec get_btc_price)
echo "Current BTC price: $PRICE"
watch -n 60 scriptmcp --exec get_btc_price
```

### MCP server mode

```bash
scriptmcp
scriptmcp --db work.db
```

## Related Pages

- [[Execution Tools]]
- [[Scheduling]]
- [[Telegram Notifications]]
- [[Terminal and Token-Free Output]]

## Next Steps

- Read [[Execution Tools]] for the MCP-side equivalents of in-process and subprocess execution.
- Read [[Scheduling]] if you want recurring execution rather than one-off CLI runs.
- Read [[Terminal and Token-Free Output]] if you are choosing between chat, terminal, file, and other output targets.
