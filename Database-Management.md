# Database Management

ScriptMCP stores scripts in a local SQLite database and lets you switch databases at runtime. This page explains the active database model, common database workflows, and the tools that control database state.

## What This Feature Does

Database management lets you separate scripts by project, environment, or purpose. Because ScriptMCP stores scripts persistently, the active database determines which scripts exist, which tasks are relevant, and where related config and output files live.

## When to Use It

Use database management when:

- you want to isolate work scripts from personal scripts
- you want a test or sandbox database
- you want separate databases per project or client
- you need to understand where ScriptMCP is storing your scripts

## How It Works

ScriptMCP uses one active SQLite database at a time.

Default locations:

| Platform | Path |
| -------- | ---- |
| Windows | `%LOCALAPPDATA%\ScriptMCP\scriptmcp.db` |
| macOS | `~/Library/Application Support/ScriptMCP/scriptmcp.db` |
| Linux | `~/.local/share/ScriptMCP/scriptmcp.db` |

If you switch databases, subsequent script creation, lookup, import/export, and related workflows operate against the new active database.

Typical data directory layout:

```text
ScriptMCP data directory/
├── scriptmcp.db
├── work.db
├── test.db
└── output/
    ├── get_time_2024-01-15_14-30-00.txt
    └── get_btc_price.txt
```

## Main Commands or Tools

- `get_database`
- `set_database`
- `delete_database`
- `search_scripts`

## Examples

### Show the active database

```text
You:    which database am I using?
Agent:  C:\Users\User\AppData\Local\ScriptMCP\scriptmcp.db
```

### Switch to a project database

```text
You:    switch to work database
Agent:  Switched to work.db
```

If a target database does not exist:

```text
You:    switch to project-x database
Agent:  Database 'project-x.db' does not exist. Create it?
You:    yes
Agent:  Switched to project-x.db
```

### Delete a non-default database

```text
You:    delete the test database
Agent:  Are you sure you want to delete 'test.db'? This cannot be undone.
You:    yes
Agent:  Database deleted.
```

## Common Patterns

- `work.db` for active project scripts
- `test.db` or `sandbox.db` for experiments
- export/import between databases for controlled sharing
- search within the active database before creating new scripts

## Pitfalls and Limits

- the default database cannot be deleted
- if you switch databases, script availability changes immediately
- users often forget that output and adjacent config such as `telegram.json` are tied to the active database context
- exporting/importing is often a better sharing workflow than keeping unrelated scripts in one database

## Related Pages

- [[Multi-Database Workflows]]
- [[Import and Export]]
- [[Scheduling]]
- [[Script Lifecycle]]

## Next Steps

- Read [[Multi-Database Workflows]] for more deliberate project and environment organization patterns.
- Read [[Import and Export]] for moving scripts between files and databases.
- Read [[Scheduling]] if your scheduled automation should be isolated by database.
