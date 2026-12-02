# Remix plugins for Claude Code

Use your own Claude plan to build, audit, deploy and debug smart contracts in [Remix IDE](https://remix.ethereum.org). Claude works in your open Remix tab: same files, same compiler, same Remix VM.

You need a Remix account whose plan includes **Your own Claude**.

## Install

```sh
claude plugin marketplace add remix-project-org/remix-claude-plugins
claude plugin install remix@remix
```

## Use

1. Open https://app.staging.remix.live, sign in, open the AI assistant, pick **Your own Claude** in the model menu and switch it on.
2. Sign Claude in to Remix (once):
   - Claude Desktop / claude.ai: Customize → Connectors → **Remix** → **Connect**.
   - Claude Code (terminal): run `/mcp`, pick **remix**, choose **Authenticate**.
3. Type `/remix:start`.
4. Try `/remix:audit`, `/remix:write-contract`, `/remix:deploy` or just ask.

## What you get

Remix tools, specialist sub-agents (audit, gas, deploy, debug, dApp) and `/remix:*` commands. Works in Claude Code and Claude Desktop.

Generated from [remix-project](https://github.com/remix-project-org/remix-project) `apps/remix-claude-bridge`. Do not edit by hand.
