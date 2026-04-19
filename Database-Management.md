# Database Management

ScriptMCP stores scripts in a local SQLite database. You can manage multiple databases and switch between them at runtime.

## Default Database Location

| Platform | Path |
|----------|------|
| Windows | `%LOCALAPPDATA%\ScriptMCP\scriptmcp.db` |
| macOS | `~/Library/Application Support/ScriptMCP/scriptmcp.db` |
| Linux | `~/.local/share/ScriptMCP/scriptmcp.db` |

## Database Structure

```
ScriptMCP data directory/
├── scriptmcp.db          # Default database
├── work.db               # Custom database (example)
├── test.db               # Custom database (example)
└── output/               # Scheduled task output files
    ├── get_time_2024-01-15_14-30-00.txt
    └── get_btc_price.txt  (append mode)
```

## Tools

### `get_database`

Returns the path of the currently active database.

```
> Which database am I using?
Active database: C:\Users\User\AppData\Local\ScriptMCP\scriptmcp.db
```

### `set_database`

Switch the active database at runtime.

**Switch to a named database:**
```
> Switch to work database
```
If the file name has no directory separators, it's resolved relative to the default ScriptMCP data directory.

**Switch to default:**
```
> Switch to default database
```

**Create a new database:**
If the target doesn't exist, ScriptMCP asks for confirmation before creating:
```
> Switch to project-x database
Database 'project-x.db' does not exist. Create it? (yes/no)
> yes
```

### `delete_database`

Delete a non-default database. Requires two-step confirmation:

```
> Delete the test database
Are you sure you want to delete 'test.db'? This cannot be undone.
> yes
Database deleted.
```

- The default database **cannot** be deleted
- If the deleted database is currently active, ScriptMCP switches to default first

## Use Cases

### Project Isolation

Keep scripts separated by project:

```
> Switch to frontend database
> Create a script called build_css that...

> Switch to backend database
> Create a script called run_migrations that...
```

### Testing

Use a test database for experiments:

```
> Switch to test database
> Create a script called experiment that...
(test freely)
> Switch to default database
(back to production scripts)
```

### Sharing Scripts

Export scripts from one database and import into another:

```
> Export get_stock_price to /tmp/get_stock_price.csx
> Switch to team database
> Load script from /tmp/get_stock_price.csx
```
