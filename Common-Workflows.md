# Common Workflows

This page documents end-to-end ScriptMCP workflows that combine multiple tools and features. It is for users who want operational flows rather than isolated code snippets or raw tool reference.

## Overview

A workflow is more than a single tool call. These examples show how ScriptMCP is actually used over time: create, inspect, run, export, reload, schedule, route output, and move between databases.

## Commands or Tools

The workflows on this page commonly combine:

- script management tools
- execution tools
- database tools
- scheduling tools
- terminal and Telegram output features

## Parameters / Options

The exact arguments vary by workflow, but the main patterns are:

- creating or loading a script first
- reusing it later through natural-language requests or tool calls
- exporting or scheduling it once it becomes stable

## Behavior Notes

- workflows often cross categories, which is why they do not fit well on a single feature or reference page
- the active database matters across every workflow
- output routing is often part of the workflow design, not an afterthought

## Examples

### Workflow: create, inspect, and reuse

```text
You:    create a script called greet that takes a name parameter and prints a greeting
Agent:  Script 'greet' created successfully.

You:    inspect greet
Agent:  (shows metadata and parameters)

You:    say hello to Alice
Agent:  Hello, Alice! Welcome to ScriptMCP.
```

### Workflow: export, edit, and reload

```text
You:    export the greet script
Agent:  Script 'greet' exported to 'greet.cs'.

You:    load the script from C:\work\greet.cs
Agent:  Script 'greet' updated from file.
```

### Workflow: schedule and monitor

```text
You:    schedule get_stock_price every 10 minutes with symbol AAPL
Agent:  Scheduled task created and started.

You:    show me the latest output from get_stock_price
Agent:  AAPL: $266.86 (+3.37, +1.28%)
```

### Workflow: sandbox then promote

```text
You:    switch to sandbox database
Agent:  Switched to sandbox.db

You:    create a script called experiment that ...
Agent:  Script 'experiment' created successfully.

You:    export experiment
Agent:  Script 'experiment' exported.

You:    switch to work database
Agent:  Switched to work.db

You:    load the script from C:\temp\experiment.cs
Agent:  Script 'experiment' loaded and created.
```

### Workflow: token-free viewing

```text
You:    show my watchlist in a new window
Agent:  (opens a terminal window)
```

## Related Pages

- [[Cookbook]]
- [[Example Scripts]]
- [[Script Lifecycle]]
- [[Terminal and Token-Free Output]]

## Next Steps

- Read [[Example Scripts]] for larger reusable script examples.
- Read [[Cookbook]] for more granular implementation fragments.
- Read [[Script Lifecycle]] if you want the conceptual model behind these workflows.
