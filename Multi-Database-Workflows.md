# Multi-Database Workflows

ScriptMCP supports multiple SQLite databases, which makes it possible to organize scripts by project, environment, or purpose. This page focuses on practical patterns for using more than one database deliberately.

## What This Feature Does

Multi-database workflows let you keep different script libraries separate while still using the same ScriptMCP runtime. This is useful for clean project boundaries, test isolation, experimentation, and selective sharing.

## When to Use It

Use multi-database workflows when:

- you want work and personal scripts separated
- you need a safe sandbox for experiments
- each project should have its own script library
- you want to move scripts between databases intentionally rather than mixing everything together

## How It Works

ScriptMCP operates on one active database at a time. You switch databases with `set_database`, then perform normal script operations in that context. Import/export workflows let you move scripts across databases when needed.

## Main Commands or Tools

- `set_database`
- `get_database`
- `delete_database`
- `export_script`
- `load_script`

## Examples

### Work vs personal split

```text
You:    switch to work database
Agent:  Switched to work.db

You:    create a script called deploy_preview that ...
Agent:  Script 'deploy_preview' created successfully.

You:    switch to personal database
Agent:  Switched to personal.db
```

### Sandbox workflow

```text
You:    switch to sandbox database
Agent:  Database 'sandbox.db' does not exist. Create it?
You:    yes
Agent:  Switched to sandbox.db
```

### Move a script between databases

```text
You:    export get_stock_price to C:\temp\get_stock_price.cs
Agent:  Script 'get_stock_price' exported.

You:    switch to team database
Agent:  Switched to team.db

You:    load the script from C:\temp\get_stock_price.cs
Agent:  Script 'get_stock_price' loaded and created.
```

## Common Patterns

- `work.db`, `personal.db`, and `sandbox.db`
- per-project databases named after the repository or client
- export/import for controlled script sharing
- testing new scripts in a sandbox before moving them into the primary database

## Pitfalls and Limits

- forgetting which database is active is the most common source of confusion
- scheduling and adjacent configuration can become confusing if databases are switched casually
- search and listing only reflect the active database, not every database on disk

## Related Pages

- [[Database Management]]
- [[Import and Export]]
- [[Scheduling]]
- [[Script Lifecycle]]

## Next Steps

- Read [[Database Management]] for the lower-level database controls.
- Read [[Import and Export]] for the file-based transfer mechanism between databases.
- Read [[Scheduling]] if your per-project databases also need recurring automation.
