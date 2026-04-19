# CLI Reference

ScriptMCP can be invoked from the command line for direct script execution outside of MCP.

## Usage

```
scriptmcp [options]
```

With no arguments, ScriptMCP starts as an MCP server (stdio transport).

## Options

| Argument | Description |
|----------|-------------|
| `--db <path>` | Use a specific database instead of default. If path has no directory separators, resolved relative to default data directory. |
| `--exec <name> [argsJson]` | Execute a script, write result to stdout |
| `--exec-out <name> [argsJson]` | Execute and also save output to a timestamped file in `output/` |
| `--exec-out-append <name> [argsJson]` | Execute and also append output to `<name>.txt` in `output/` |
| `--exec-out-rewrite <name> [argsJson]` | Execute and also overwrite `<name>.txt` in `output/` each run |
| `--path <filepath>` | Custom output filepath (requires an `--exec-out*` mode). For `--exec-out`, the timestamp is postfixed to the base filename; for append/rewrite the filename is used as-is. |
| `--telegram [filepath]` | Send output to a Telegram channel (works with any `--exec*` mode). Optionally specify the path to `telegram.json`; defaults to `telegram.json` beside the database. |

## Examples

### Basic Execution

```bash
# Run a script
scriptmcp --exec get_time

# Run with arguments
scriptmcp --exec get_stock_price '{"symbol":"AAPL"}'
```

### With Custom Database

```bash
# Use a specific database file
scriptmcp --db "C:\Data\work.db" --exec get_time

# Relative to default data directory
scriptmcp --db test.db --exec get_time
```

### Output Persistence

```bash
# Save to timestamped file
scriptmcp --exec-out get_btc_price
# Creates: output/get_btc_price_260115_143000.txt

# Append to stable file
scriptmcp --exec-out-append get_btc_price
# Appends to: output/get_btc_price.txt

# Overwrite stable file each run
scriptmcp --exec-out-rewrite get_btc_price
# Overwrites: output/get_btc_price.txt

# Custom output path (timestamped)
scriptmcp --exec-out get_btc_price --path C:\Reports\btc.txt
# Creates: C:\Reports\btc_260115_143000.txt

# Custom output path (rewrite)
scriptmcp --exec-out-rewrite get_btc_price --path C:\Reports\btc.txt
# Overwrites: C:\Reports\btc.txt
```

### Telegram Notifications

Send script output to a Telegram channel. Requires a `telegram.json` file:

```json
{
  "botToken": "123456:ABC-DEF...",
  "chatId": "-1001234567890"
}
```

By default, ScriptMCP looks for `telegram.json` beside the database. You can specify a custom path.

```bash
# Send output to Telegram (uses default telegram.json)
scriptmcp --exec get_btc_price --telegram

# Send output to Telegram with custom config
scriptmcp --exec get_btc_price --telegram C:\config\telegram.json

# Combine with file output
scriptmcp --exec-out-rewrite get_btc_price --telegram
```

### Integration with Other Tools

```bash
# Pipe output to another command
scriptmcp --exec get_stock_price '{"symbol":"MSFT"}' | jq .

# Use in a shell script
PRICE=$(scriptmcp --exec get_btc_price)
echo "Current BTC price: $PRICE"

# Combine with watch (Linux/macOS)
watch -n 60 scriptmcp --exec get_btc_price
```

## MCP Server Mode

```bash
# Start as MCP server (default)
scriptmcp

# Start with custom database
scriptmcp --db work.db
```

The MCP server communicates via stdio and is typically launched by an MCP client (Claude Desktop, Claude Code, etc.) rather than invoked directly.
