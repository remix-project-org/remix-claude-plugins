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

Remix shows a step-by-step guide for all of this: the **Use your own Claude** button in the Remix top bar.

## Permissions

In Claude Code the plugin lets Claude use the Remix tools without asking each time (a `PreToolUse` hook in `plugins/remix/hooks/hooks.json`). These tools only act inside your open Remix tab. Transactions on a real network are still confirmed in your wallet, and Remix can ask for every change if you turn on **Also approve every change in Remix**. In Claude Desktop and claude.ai, choose **Always allow** the first time Claude asks to use a Remix tool.

## What you get

Remix tools, specialist sub-agents (audit, gas, deploy, debug, dApp) and `/remix:*` commands. Works in Claude Code and Claude Desktop.

Generated from [remix-project](https://github.com/remix-project-org/remix-project) `apps/remix-claude-bridge`. Do not edit by hand.
