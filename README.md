# CMDOP plugin

[CMDOP](https://cmdop.ai) lets the AI agent you already use work on your own computers over MCP:
run commands and long tasks, read and change files, and check how a machine is doing. Screen control
is also available on macOS and on Linux with X11 when you switch it on.

This repository is a small plugin: the MCP connection and one skill that tells the agent how to use it.
It contains no server code. The CMDOP server and machine program are closed source. The files here are
MIT licensed.

## Before you start

1. Install CMDOP on a computer you want the agent to reach (macOS or Linux; Windows is not supported yet):

   ```sh
   curl -fsSL https://install.cmdop.ai | sh
   cmdop setup
   ```

2. Open your CMDOP page and copy your server address (**Agents**, then **Connect agent**). It looks like
   `https://your-address.cmdop.dev/mcp/`.

## Claude Code

```
/plugin marketplace add commandoperator/cmdop-plugin
/plugin install cmdop@cmdop
```

Enter your server address when asked, then run `/mcp`, pick cmdop and sign in.

The plugin needs your own address, so it is meant for Claude Code. In claude.ai chat and Cowork, add
your address as a custom connector instead.

## Gemini CLI

Google moved individual users from Gemini CLI to Antigravity CLI in June 2026. This section is for people
who still use Gemini CLI.

```sh
gemini extensions install https://github.com/commandoperator/cmdop-plugin
```

Enter your server address when asked, restart Gemini CLI, then run `/mcp auth cmdop`. We have not run the
sign-in and tool calls in Gemini CLI ourselves.

## Only the skill

```sh
npx skills add commandoperator/cmdop-plugin
```

This adds the instructions, not the connection. Add your server address to your agent as an MCP server:
[setup guides](https://docs.cmdop.ai/guides/connect).

## What the agent may do

When you sign in, your CMDOP page shows what the app will be able to do. For well-known apps the main
button is **Allow full access**, which includes running commands. **Only let it read files** is the
narrower choice. You can change or disconnect an agent under **Agents** at any time. Disconnecting ends its access at once and
asks the tasks it started to stop; if a computer cannot be reached, the page says a task may still run there.
Pausing a computer stops everything CMDOP runs on it.

An agent that may run commands acts with the rights of the user running CMDOP.
[Security model](https://docs.cmdop.ai/concepts/security-model).

## Data

The plugin connects only to the address you enter. Calls pass through the CMDOP server, which can read
them in transit; its record keeps a fingerprint of each call's arguments, not the arguments. Your
computer keeps its own record of calls with their arguments (30 days or 500 MiB).
[Privacy](https://cmdop.ai/legal/privacy) · [Terms](https://cmdop.ai/legal/terms) ·
[Support](https://cmdop.ai/contact) · security reports: security@cmdop.ai
