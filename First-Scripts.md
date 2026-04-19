# First Scripts

This page gives you a deliberate set of early ScriptMCP examples so you can learn the core script patterns quickly. It covers a first code script, a first parameterized script, a first instructions script, and a first import/export workflow.

## Goal

By the end of this page, you should understand the three main beginner patterns:

- a simple reusable code script
- a parameterized script
- an instructions script

You should also understand that scripts can move between the database and local files.

## Prerequisites

- ScriptMCP is installed and registered
- Your agent can already reach the ScriptMCP MCP server

## Steps

### 1. First code script

Ask your agent:

```text
Create a script called hello_world that prints Hello, World!
```

The script will be stored in the ScriptMCP database and can be reused later.

Example script body:

```csharp
Console.Write("Hello, world!");
```

Example use:

```text
You:    say hello to the world
Agent:  Hello, world!
```

### 2. First parameterized script

Ask your agent:

```text
Create a script called greet that takes a name parameter and prints a greeting
```

Example script body:

```csharp
Console.Write($"Hello, {name}! Welcome to ScriptMCP.");
```

Example use:

```text
You:    say hello to Alice
Agent:  Hello, Alice! Welcome to ScriptMCP.
```

### 3. First instructions script

Not every script has to be code. Some are best represented as reusable instructions for the agent.

Example request:

```text
Create a script called find_stock_symbol with these instructions:
1) Take the user's description and search Yahoo Finance for a matching ticker
2) Return the ticker symbol, company name, and exchange
```

Example use:

```text
You:    find the stock ticker for "that electric car company elon runs"
Agent:  TSLA — Tesla, Inc. (NASDAQ)
```

### 4. First export/import workflow

Scripts do not have to live only in the database. You can export them to files and load them back in.

Example workflow:

```text
You:    export the greet script
Agent:  Script 'greet' exported to 'greet.cs'.

You:    load the script from C:\work\greet.cs
Agent:  Script 'greet' updated from file.
```

## Expected Result

You should now understand the difference between a simple code script, a parameterized script, and an instructions script, and you should know that scripts can be stored in the database or moved to and from files.

## Variations

- If you want terminal-delivered output instead of chat output, continue to [[Terminal and Token-Free Output]].
- If you want recurring execution, continue to [[Scheduling]].
- If you want to understand which script type to choose, continue to [[Script Types]].

## Common Pitfalls

- Treating instructions scripts as if they were compiled code scripts
- Forgetting that exported scripts can be reloaded into the database after editing
- Assuming every natural-language request should create a new script instead of reusing an existing one

## Related Pages

- [[Getting Started]]
- [[Script Types]]
- [[Import and Export]]
- [[Script Lifecycle]]

## Next Steps

- Read [[Script Types]] to understand when to choose `code` vs `instructions`.
- Read [[Import and Export]] for a deeper treatment of file-based workflows.
- Read [[Script Lifecycle]] to understand inspection, updating, deletion, and search.
