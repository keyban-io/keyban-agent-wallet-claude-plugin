# Keyban Agent Wallet for Claude

This plugin gives Claude a Keyban Agent Wallet: a USDC wallet owned by the
agent, whose spending policy Keyban enforces before it signs (per-payment cap,
daily, weekly and monthly budgets, destination rules, and a threshold above
which a human must approve). With it Claude can pay online services that charge
through x402, read its balance and spending, wait for a person's approval, and
draft and run budgeted missions.

This repository is generated from Keyban's sources on each release of
[`@keyban/cli`](https://www.npmjs.com/package/@keyban/cli): do not edit it by
hand.

## What it holds

- `.mcp.json`: the local MCP server `agent-wallet`, run as
  `npx -y @keyban/cli@0.9.0 mcp`. The version is pinned; each CLI release
  publishes a new plugin version.
- `skills/keyban-agent-wallet/SKILL.md`: the operating guide Claude follows to
  use the wallet, and to set one up when the user has none yet.

## Getting started

1. Sign up at https://admin.keyban.io: sign-up creates your organization and its
   first wallet.
2. On the wallet page, **Connect the agent** gives the line that installs the
   wallet on this machine; give it to Claude.
3. Fund the wallet with USDC, or use the welcome offer, and accept Keyban's terms.

Guide: https://docs.keyban.io/solutions/agent-wallet/introduction

## What it runs, sends and fetches

- **Runs**: `npx` downloads `@keyban/cli` at the pinned version from the npm
  registry (`registry.npmjs.org`) and starts it locally over stdio.
- **Stores**: the wallet's file, `~/.config/keyban/wallets/<wallet id>.json`
  (mode 600), holding its API key and the agent's key share, which never leaves
  the machine; and a random installation id in `~/.config/keyban/telemetry.json`.
- **Sends to Keyban's API** (`api.prod.keyban.io` by default, the API of the
  wallet's file otherwise): the wallet's requests (balance, payments to check
  against the policy and co-sign, approvals, missions), authenticated with the
  wallet's API key.
- **Calls the x402 services you pay**: the URL, method and body of a payment go
  to the seller you ask Claude to pay, and nowhere else.
- **Telemetry**: a few diagnostic events (CLI version, OS, Node.js version,
  installation id, the wallet's application id and address, and cleaned error
  messages) go to Keyban's API. They never carry keys, tool arguments, amounts,
  recipients or response bodies. Turn them off with `KEYBAN_TELEMETRY_DISABLED=1`
  or `DO_NOT_TRACK=1`. The full list: https://www.npmjs.com/package/@keyban/cli#telemetry

## Privacy policy

- **Collected**: your account details, your wallets, their policies, their
  payments and missions, and the telemetry above.
- **Used for**: operating your wallets, enforcing their policy, billing, support,
  and finding where an installation fails.
- **Stored**: by Keyban; the wallet's key share stays on your machine.
- **Shared**: with the x402 sellers you pay (the payment and its request only),
  and the blockchain the wallet runs on, which makes its transactions public.
- **Retention, rights and contact**: see Keyban's privacy policy,
  https://www.keyban.io/en/privacy-policy/, or write to dpo@keyban.io.

## Support

support@keyban.io

## License

Apache-2.0, see [LICENSE](LICENSE).
