# ScriptMCP Wiki

ScriptMCP gives your AI agent a persistent set of tools that grow with you. Instead of generating the same code every conversation, the agent writes a script once, stores it, and reuses it from then on — getting faster and more capable the more you use it, while preserving tokens by skipping repeated generation and keeping large outputs out of the conversation entirely.

## What It Looks Like in Practice

```text
You:    create a script that returns the current BTC price
Agent:  Script 'get_btc_price' created successfully.

You:    what's bitcoin at?
Agent:  $94,821.00

You:    (two weeks later) what's bitcoin at?
Agent:  $97,340.00
```

The second and third requests cost no generation — the agent just called the stored script.

## What You Can Do With It

**Build a personal toolbelt.**
Ask the agent to create a script for anything repetitive — fetching prices, checking system status, formatting data, calling an API. Every script you create becomes a permanent tool the agent can recognize and reuse.

**Run scripts on a schedule.**
Schedule any script to run automatically every N minutes. Results are saved to a file or delivered to Telegram — no manual prompting required.

**Display output without flooding the chat.**
Open large tables, watchlists, or reports directly in a terminal window. The agent sends output there instead of printing it into the conversation.

**Organize scripts by project.**
Keep work scripts and personal scripts in separate databases. Switch between them at runtime without restarting anything.

**Build scripts that use other scripts.**
Scripts can call each other, share helper code, and run in parallel — so small focused scripts compose into larger workflows naturally.

## More Examples

### Scheduling

```text
You:    schedule get_stock_price every 10 minutes with symbol AAPL
Agent:  Scheduled task created and started.

You:    what was the last result?
Agent:  AAPL: $266.86 (+3.37, +1.28%)
```

### Terminal output

```text
You:    show me my tech watchlist in a new window
Agent:  (opens a Windows Terminal window with the table — nothing printed in chat)
```

### Live display

```text
You:    stream get_btc_price in a new window, refresh every 3 seconds
Agent:  (opens a terminal window that updates the price live)
```

## Start Here

- [[Getting Started]] — install ScriptMCP and create your first script in a few minutes
- [[Installation and Registration]] — detailed setup for each supported AI client
- [[First Scripts]] — your first code script, parameterized script, and instructions script
