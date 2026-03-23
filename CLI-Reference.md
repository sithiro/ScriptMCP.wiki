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
# Creates: output/get_btc_price_2024-01-15_14-30-00.txt

# Append to stable file
scriptmcp --exec-out-append get_btc_price
# Appends to: output/get_btc_price.txt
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
