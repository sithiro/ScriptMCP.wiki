# Troubleshooting

This page collects concrete failure scenarios and how to diagnose them. It is the main debugging page for ScriptMCP installation, compilation, runtime, database, output, and scheduling problems.

## Overview

Use this page when something is failing, not when you are just learning the product. The goal is to map recognizable problems to likely causes and the next diagnostic step.

## Commands or Tools

The most commonly relevant tools during troubleshooting are:

- `inspect_script`
- `get_database`
- `search_scripts`
- `read_scheduled_task`
- `list_scheduled_tasks`

## Parameters / Options

Important diagnostic context often includes:

- active database
- script type
- whether the script is in-process or subprocess-based
- whether output is going to chat, terminal, file, or Telegram

## Behavior Notes

- many “missing script” issues are actually active-database issues
- many “script won’t compile” issues are environment or directive issues
- many “no output” issues are output-routing misunderstandings rather than execution failures

## Examples

### Compilation failed even though the code looks correct

Common causes:

- missing `using` for a namespace that is not auto-included
- trying to use a NuGet-only package
- async code written as though the entry point were async-friendly
- invalid `#load` file structure

What to do next:

- inspect the script source
- check the runtime assumptions against [[Scripting Environment]]
- check directives against [[Directives]]

### Script works in tests but not through MCP

Possible causes:

- the running MCP server is not on the build you think it is
- the active database differs from the one used in tests
- the runtime environment assumptions differ from your local dev environment

### “The script is missing”

Common cause:

- the active database changed

What to do next:

- ask which database is active
- list scripts in the current database

### Scheduled task exists but output is not where expected

Possible causes:

- the output mode is different from what you assumed
- the task is writing append output instead of timestamped output
- you are reading the wrong database/output directory context

### Telegram notification didn’t arrive

Possible causes:

- missing or invalid `telegram.json`
- wrong chat ID or bot token
- Telegram API failure

Remember:

- Telegram warnings do not necessarily fail the underlying script run

## Related Pages

- [[FAQ]]
- [[Database Management]]
- [[Scheduling]]
- [[Telegram Notifications]]

## Next Steps

- Read [[FAQ]] if your question is actually conceptual rather than operational.
- Read [[Database Management]], [[Scheduling]], or [[Telegram Notifications]] if the failure clearly belongs to one of those domains.
- Read [[Limits and Gotchas]] for known product constraints that may not be bugs.
