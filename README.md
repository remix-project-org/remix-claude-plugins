# Remix plugins for Claude Code

Use your own Claude plan to build, audit, deploy and debug smart contracts in [Remix IDE](https://remix.ethereum.org). Claude works in your open Remix tab: same files, same compiler, same Remix VM.

You need a Remix account whose plan includes **Your own Claude**.

## Install

```sh
claude plugin marketplace add remix-project-org/remix-claude-plugins
claude plugin install remix@remix
```

## Use

1. Open https://remix.ethereum.org, sign in, open the AI assistant, pick **Your own Claude** in the model menu and switch it on.
2. Start `claude` and type `/remix:start`. The first time, run `/mcp`, pick **remix**, choose **Authenticate** and sign in.
3. Try `/remix:audit`, `/remix:write-contract`, `/remix:deploy` or just ask.

## Plugins

- **remix**: Remix tools, sub-agents (audit, gas, deploy, debug, dApp) and `/remix:*` commands. Recommended.
- **remix-live** (experimental): also lets you chat from the Remix AI panel; needs a bridge token from Remix and Claude Code channels.

Generated from [remix-project](https://github.com/remix-project-org/remix-project) `apps/remix-claude-bridge`. Do not edit by hand.
