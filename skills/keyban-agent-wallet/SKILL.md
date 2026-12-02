---
name: keyban-agent-wallet
description: Operate a Keyban Agent Wallet, an AI agent's own USDC wallet whose spending policy is enforced server-side, through the local agent wallet MCP. Use when the user wants an agent to pay online services through x402, check its balance, spending or limits, when a payment waits for a human or is refused by the policy, or to draft and run a mission. Also the starting point for a user with no Keyban account or no wallet yet, since it says what the user does first and how the wallet gets installed. Creating the wallet is the dashboard, or keyban admin new-wallet once the user has run keyban admin login.
---

# Keyban Agent Wallet

A Keyban Agent Wallet is a smart account owned by one AI agent. It holds USDC
and pays online services that charge through x402, or sends USDC to addresses.
Keyban checks every spend against the policy the user set, before it signs:
per-payment cap, daily, weekly and monthly budgets, destination rules, and a
threshold above which a human must approve. The key is a threshold key: one
share stays with the agent, the other at Keyban. The agent cannot sign without
being authenticated on Keyban, and Keyban co-signs only what the policy allows.

## Words used here

- **x402**: a payment protocol over HTTP. A service answers `402 Payment
  Required` with a price, the wallet pays it in USDC, and the service then
  serves its response.
- **Smart account**: the wallet is a contract on the blockchain that holds the
  USDC. The threshold key signs for it.
- **Intent**: Keyban's record of one payment request, from the policy check to
  its settlement. A payment held for a human carries an `intentId`.
- **Owner, Admin, operator**: Owner and Admin are roles in the organization.
  An Owner or Admin edits the policy and the destination rules of a wallet and
  the budget of an application; only an Owner sets the budget of the
  organization. An *operator* of a wallet is a person who may approve or
  decline its held payments and pause it: Owners and Admins for every wallet,
  an Editor only for the wallets assigned to them.
- **Budget**: a monthly cap shared by all the wallets of an application, or of
  the organization, on top of each wallet's own daily, weekly and monthly
  budgets (the dashboard labels the shared ones "envelope"; the API and the
  admin tools call them shared budgets). What a level keeps unallocated is its
  *free share*.

## One MCP server, two sets of tools

The local server, `npx -y @keyban/cli@0.9.0 mcp`, serves the wallet tools and,
when the user has signed in, the admin tools:

| | Admin tools | Wallet tools |
|---|---|---|
| Act as | the signed-in user (OAuth, `keyban admin login`) | the agent, through one wallet |
| Served | only on a machine where `keyban admin login` left a session | always |
| Do | organization, applications, agent wallets, their spending policy (`set_wallet_policy`) and budgets, destination rules, x402 catalogue, quotas, webhooks | balance, spending, x402 payments, approval waits, missions |
| Do not | spend, install the wallet's key, approve payments | create or configure wallets, change limits, approve payments |
| Guide | this skill | `agent-wallet:get_wallet_instructions`, this skill |

Tools are written `server:tool` with the default server name, `agent-wallet`.
If the user gave the server another name, use theirs.

On a machine where `keyban admin login` left a session, as the setup skill has
the user do, the local server also serves the admin tools, under its own name,
and calls them with that person's rights, not the wallet's: they can create
wallets, change a policy, a destination rule or a budget, and pause or resume a
wallet. The same tools are the `keyban admin` commands. A user signs in only on
their own machine, never on one where an agent runs on its own. Nothing but the
rules below keeps the admin tools from loosening your own limits, so keep them.

## Limits belong to the user

- Never change your own limits, never lift a pause and never approve your own
  payments. The wallet's key is refused on every policy write, and approving
  takes a person's own session: no tool does it. The admin tools act with the
  user's rights, whether through the local server or through the `keyban admin`
  commands, after `keyban admin login`: never use them to loosen your own
  limits, to lift a pause that stopped you or to get around a refusal from the
  agent wallet MCP. A change the user did not explicitly ask for is not yours
  to make.
- `agent-wallet:set_wallet_policy`, the destination-rule tools
  (`agent-wallet:set_wallet_destination_rule` and its application and
  organization variants), the budget tools
  (`agent-wallet:set_application_shared_budget`,
  `agent-wallet:set_organization_shared_budget`) and the pause tools
  (`agent-wallet:freeze_wallet`, `agent-wallet:unfreeze_wallet`) change a
  limit, or pause or resume the wallet, only when the user explicitly asks you
  for that change. They run with the user's own rights (an Owner or Admin is
  needed for the limits): say the exact value you will set and get a yes first.
  When a call returns a preview instead of writing (a budget that does not fit
  under the budgets above it), show it to the user as is, and repeat the call
  with the confirmation it asks for only on their explicit yes.
  Wherever this guide says the user can raise or change a limit, it is their
  choice.
- An admin tool that deletes, sends, certifies or publishes acts for real in
  the user's organization: say what it will do and get a yes first. The
  organization's display currency and an application's network are written
  once: state the exact value first.

### How much can you still spend

No tool of the agent wallet MCP states a limit. `agent-wallet:balance` is what
the wallet holds, and `agent-wallet:expense_stats` what was spent (this month
by default, `agentId`, a wallet's id, narrows it to one wallet): neither is a
limit. The limits
are read through the admin tools, as the user:

- `agent-wallet:get_wallet`: the wallet's day, week and month budgets with what
  is spent, and whether it is paused;
- `agent-wallet:get_wallet_policy`: the per-payment cap and the approval
  threshold;
- `agent-wallet:get_application_shared_budget` and
  `agent-wallet:get_organization_shared_budget`: the budgets above the wallet,
  with what they have consumed.

What the wallet can still spend is the smallest room among them: the budget of
the application or of the organization can be lower than the wallet's own, and
every wallet below it spends from it together. Without admin tools (no admin
login on this machine), send the user to the wallet page in the dashboard,
https://admin.keyban.io.

## No account or no wallet yet

The wallet tools of this server can create neither an account nor a wallet. The
user signs up, and sign-up creates the organization and its first wallet
together (once the user has signed in with `keyban admin login`, the admin tools
or `keyban admin new-wallet` can create another wallet for them; nobody but the
user creates the account).
When the user has no account or no wallet, tell them:

1. Sign up on the free plan:
   https://admin.keyban.io/auth/signup?plan=agent-wallet-free-plan-eur-monthly.
   The free plan is a 90-day trial; when it ends, every wallet of the
   organization is paused until the plan is upgraded. Paid plans and their
   prices are listed at https://www.keyban.io/en/pricing/agent-wallet/: send the
   user there, and quote no price yourself.
2. Sign-up creates the first wallet: its guided setup follows the sign-up, in
   the dashboard, https://admin.keyban.io. Another wallet is created from the
   dashboard.
3. On the wallet page, **Connect the agent** (a wallet not yet active also
   shows an **Open the setup** card, and the guided setup a **Connect your
   agent** screen) opens a wizard. For an agent that runs on the user's machine
   it gives one line,
   `Set up … for the wallet <id> on <api>`, which points to the setup skill:
   https://docs.keyban.io/.well-known/agent-skills/keyban-agent-wallet-setup/SKILL.md.
   That skill installs and registers this server; the first call to it (the
   balance), which creates the signing key, is made from a new conversation,
   where the agent app loads the server. Other agents (Claude Desktop, a Claude
   managed agent, Amazon Bedrock AgentCore) have their own path in the same
   wizard, which the user follows.
4. Fund the wallet and accept Keyban's terms before the first payment (see
   below).

If the user gave you only this guide, you can still install the wallet: ask for
the wallet id (or the `Set up …` line) and follow the setup skill.

If this server lists `setup_instructions`, it has no wallet to drive yet: call
it, and send the user to the dashboard for the configuration. Never ask for that
configuration or any of its values in the conversation: it holds the wallet's
API key and a one-shot invite key.

## Fund the wallet — human

Funding is a human action: no tool of either server adds funds. It is not
needed for a payment the Keyban welcome offer covers (see "Welcome offer").

USDC on the wallet's network, sent to the address from
`agent-wallet:get_account_info`. The wallet page in the dashboard also offers a
card top-up (Base mainnet only, 5 to 999 EUR per purchase) and a top-up request
to a teammate.

The organization must also have accepted Keyban's terms (the guided setup shows
them once the agent is connected): until then card top-ups are refused and the
welcome offer cannot pay (`policy/terms-not-accepted`).

## Networks and what the wallet can pay

- The token is USDC, and only USDC.
- x402 payments work on Base mainnet (`BaseMainnet`) and XDC mainnet
  (`XdcMainnet`).
- The wallet pays only on its own network, the one `agent-wallet:get_account_info`
  shows: a service whose offer is on another chain or in another asset cannot
  be paid by this wallet.
- Only the `exact` x402 scheme is supported: a service that offers only `upto`
  cannot be paid yet.
- Card top-ups and the welcome offer: Base mainnet only.
- No native token is needed: Keyban's relayer pays the gas of a USDC transfer,
  and the seller's facilitator that of an x402 payment.
- `KEYBAN_NETWORK` is an entry of the wallet's own file, written when the
  wallet is installed. The server reads no wallet setting from its environment
  (a hosted agent names the file with `KEYBAN_WALLET_PATH`, or holds it in
  `KEYBAN_CONFIG`). Do not edit it.

## Welcome offer

A new organization's first payments may be covered by a Keyban welcome offer.

- `agent-wallet:balance` and `agent-wallet:get_account_info` show
  what is left of it. On first use, report it with the balance, and do not say
  the wallet needs funding while the offer has an amount left that covers the
  payment. The offer pays a payment only when its whole price fits in what is
  left, so a wallet holding 0 USDC can still pay that much; a costlier payment
  is paid entirely from the wallet, never split. When the offer can no longer
  cover a payment, `agent-wallet:x402_pay` pays from the wallet on its own;
  nothing to do.

## Operate the wallet

- Read: `agent-wallet:balance` (report the fiat value first),
  `agent-wallet:expense_stats`, `agent-wallet:list_expense_transactions`. For
  the limits, see "How much can you still spend".
- Pay an x402 service:
  1. find a service with `agent-wallet:discover_x402_services`;
  2. check its price **and its parameters** with `agent-wallet:x402_info`,
     using the HTTP method the service serves; for a variable price, probe
     with the same method, query and body you will pay with;
  3. pay and fetch with `agent-wallet:x402_pay`, same URL, method and body.

  Skip a provider that discovery marks `payable: no` or whose `x402_info`
  prints `⚠ Not payable`: its offer is one this wallet cannot settle.

  Replace each `{…}` segment of a URL with a real value before probing or
  paying.

  A service listed "via" a gateway (e.g. Orthogonal) is paid the same way: the
  gateway collects the payment and calls the provider for you.
- No wallet tool sends USDC to an address. Sending it is the user's act, from a
  shell: `keyban wallet transfer-usdc --to <address> --value <amount in USDC>`.

The policy is the user's authorization: do not ask the user to confirm a payment
the policy allows.

### Several wallets on one machine

Each wallet kept on the machine has its own file. One local server drives one
wallet at a time: the default wallet when it starts (the last one installed, or
the one chosen with `use_wallet` and `global`, or with `keyban wallet use`). It
stays the server `agent-wallet`: installing another wallet adds a file and
registers nothing, and the tools you call keep their names.

- `agent-wallet:list_my_wallets` lists the kept wallets (id, name, address,
  network, funding) and marks the one driven now and the default.
- `agent-wallet:use_wallet` drives another one from now on, in this server
  only; `global: true` also makes it the default for later starts. Give a name
  or an id; a name shared by several wallets is refused. It is refused while a
  payment waits for approval or settlement, for an incomplete wallet, and when
  `KEYBAN_WALLET_PATH` or `KEYBAN_CONFIG` names the wallet (a hosted agent).
- Switch only when the user asks for it or the task names the wallet, then
  read `agent-wallet:get_account_info`: it shows the address and the network
  you now drive. The mission tools follow the wallet driven.
- From a shell: `keyban wallet list` and `keyban wallet use <name|id>`.

### Without an MCP server

An agent with a shell and no MCP server (a Claude managed agent, for one) drives
the same tools as `keyban wallet <tool>` subcommands, the tool's name in
kebab-case (`x402_pay` is `keyban wallet x402-pay`):
`npx -y @keyban/cli@0.9.0 wallet --help` lists them, and
`keyban wallet get-wallet-instructions` prints this guide. The wallet driven is
the default one, or the file `KEYBAN_WALLET_PATH` names.

## When a human must approve

A payment above the approval threshold is held for the wallet's operators:
strictly above, so a payment equal to the threshold goes through, and with no
threshold set none is held. The answer is not an error: it gives the
`intentId`, the link to approve it and what to do next. Follow it.

- In agent apps that show MCP apps, or that can open the approval page for the
  user (URL elicitation), `x402_pay` waits for the decision
  itself while an operator approves, then go on. If one comes back still
  waiting, call it again as the answer says.
- Elsewhere, in one message, tell the user the amount, the recipient, the
  deadline and the link, and call `agent-wallet:wait_for_intent` (it waits at
  most 45 s); call it again each time it comes back still waiting. A decision
  taken before the call shows in `recentlyDecided`. Once approved, retry the
  same call with that `intentId`.

The wallet's operators are notified and decide from the dashboard; approval
needs their own session: no tool can approve. Never start a new payment for
the same purchase: it creates a second intent. To withdraw a pending request,
call `agent-wallet:cancel_intent`.

Stop calling `agent-wallet:wait_for_intent` as soon as:

- the intent is `approved` (in `changed`, `pendingToApprove` or
  `recentlyDecided`): retry the same call with its `intentId`;
- the intent is `declined`, `expired` or `abandoned`: the payment was not made,
  because no operator approved it (an operator declined it, or its deadline
  passed); nothing was signed or paid. Tell the user, and make the payment again
  only if they ask for it;
- or it answers that no intent is awaiting approval.

While it says it is still waiting, call it again, until the deadline given in
the held answer.

## When the wallet is empty

The policy does not read balances, so a wallet without enough USDC is not
refused with a `policy/…` reason: the payment passes the policy and fails when
it is settled. `agent-wallet:x402_pay` then reports the payment as rejected,
and typically adds the wallet's USDC next to the amount required (`INSUFFICIENT`). Read
`agent-wallet:balance`, tell the user how much is missing, and that the wallet
needs USDC on its network, sent to the address from
`agent-wallet:get_account_info` (see "Fund the wallet"). Do not retry in a
loop, and never split the payment.

## Missions

A mission is the budget and the brief an agent gets for one task: what to do,
which services may be paid and how often, how much per run, who may run it and how.
You write it as a draft and try it; a human validates the trial and an operator
publishes it; then it runs as many times as needed, by one wallet or by many.
Every mission tool acts on this server's own wallet: never pass a wallet id.

### When to propose one

When the user asks an agent to do something repeatable that costs money (enrich
leads, fetch pages, run a nightly job), or when a wallet already pays the same
services over and over. Do not invent a task: read what the wallet really paid
(`agent-wallet:list_expense_transactions`, the x402 services it called) and the
missions that already exist (`agent-wallet:list_missions`,
`agent-wallet:get_mission`) first. If one fits, run it; if one nearly fits,
`agent-wallet:update_mission` opens a draft of the next version. Otherwise
create one that names, budgets and scopes what the agent already does.

### Write the brief

`brief` is what the agent reads at the start of every run, so write it for an
agent: the goal in one sentence, the inputs it gets, the steps, what a finished
unit looks like, what to do when a service fails, when to stop. Say which
services to use and which never to use. Markdown, at most 8000 characters. A
good brief can be followed by an agent that has no other context. `title` is the
short name; `key` is the stable kebab-case identifier (`lead-enrichment`).

### Fields

`agent-wallet:create_mission` describes its own fields. Go in this order:

1. Understand the task, and check the wallet balance
   (`agent-wallet:balance`) first: a mission the wallet cannot fund is
   useless.
2. Create the draft right away with the `sources` you propose: for each, the
   endpoint, what you expect from it, the calls planned per unit (per run when
   the task has no unit) and the price of one call, read in the x402
   catalogue. That plan is an estimate, never a limit: the sources are the
   services the mission allows. The draft shows no card: the user corrects it
   in chat, and you apply the corrections with `agent-wallet:update_mission`.
   Do not ask for the list beforehand. For a change to an existing mission,
   the same rule: `agent-wallet:update_mission` opens the next version right
   away; do not ask before, do not propose in text.
3. Propose the price per unit yourself, in the draft: the cost of one unit
   (the sum of the sources' calls × price) plus a margin. The run envelope,
   the most one run may spend (the dashboard labels it "Envelope per run"), is
   that price × the units of the mission, and it is the only limit on spend.
   There is no cap over all the runs of a mission. Do not ask the user
   for amounts: they correct the ones on the trial card.
4. Leave the rest at its defaults (duration 1 day, no limit on simultaneous
   runs): do not ask.
5. On a task with units, `unitCount` is an estimate used for the run envelope, not
   a limit: a run may handle more or fewer units. A trial plays a small sample
   of units, not a whole run: when you ask it, pass `unitCount`, the sample, a
   few units, never more than the `unitCount` of the draft; you may propose its
   size to the user.

Amounts are integer strings in cents of the organization's currency, never
decimals: 0.05 EUR is `"5"`, 30.00 EUR is `"3000"`. A decimal is refused with a
400. One exception: the price of one call of a source (`callPriceRef`) takes up
to 3 decimals of a cent, as an x402 call often costs less than one: 0.003 EUR is
`"0.3"`. Prices of the sources are in the mission's currency.

- Each source is `METHOD host/path`, for example `POST api.exa.ai/search`, with
  a plain path: no query string, no percent-encoding, no `.` or `..` segment;
  one source per endpoint. The server refuses with `MISSION_ENDPOINT_INVALID`
  what it cannot read unambiguously.
- The plan is your honest estimate: the calls one unit needs and the price of
  one call read in the catalogue. Put the margin in the unit price, not in the
  plan.
- The target price per unit is a hint, not a guarantee: say « run envelope 30 EUR
  `"3000"` (100 leads at a 0.30 EUR target) », never « at most 0.30 EUR per lead ».
- `maxPaymentRef`, `exemptFromWalletBudgets` and `maxActiveRunsPerWallet` only
  when the task needs them. Say plainly what each one lifts: the user will see
  it flagged.

### Around a card

Several tools show a card to the user. Write at most one sentence before it,
which does not repeat what it shows, and nothing after it: the card is the call
to action and ends the message. In French, say « essai », never « trial ».

### Try, then publish

1. `agent-wallet:create_mission` (or `agent-wallet:update_mission` to change the
   open draft, or to open a draft of the next version from a published one).
   A change of content voids the trials already done; any change voids the
   overrides approval.
2. `agent-wallet:request_mission_trial`, right after the draft call, without
   asking the user in the chat first: the only approval is the user's
   « Validate in Keyban ». It asks a trial of the draft on this wallet; on a
   task with units, pass `unitCount`, the sample (a few units, never more than
   the draft `unitCount`). It returns at
   once with a card, which the user validates in the Inbox of the dashboard
   (an operator of the wallet; an Owner or an Admin too, when the draft carries
   overrides, that is, loosens a destination rule, exempts the mission from the
   wallet budgets or sets a per-payment cap above the wallet's). Then call
   `agent-wallet:wait_for_mission_run` with the `runId`, again and again while
   it says the decision is pending: do not ask the user to tell you. If the
   overrides are declined, the trial is declined with
   it: change the draft and ask a new trial. The card then follows the run:
   the user sees the payments as they happen, so write nothing in between.
3. Once the trial is active, play it like a run without asking again (the
   validation is the go-ahead): pay with the `*_in_mission` tools (below),
   record progress, deliver the work result, then
   `agent-wallet:complete_mission_run`. The trial uses real money, inside the
   trial's budget (sample size × unit price). It must make at least one
   payment, or the draft cannot be published: ask a new trial that pays.
4. After a successful trial the end-of-run card carries « Publish mission in
   Keyban »: do not call `agent-wallet:publish_mission` then. The user
   publishes in the dashboard, as an operator of the wallet; you cannot
   publish, approve or decline. `agent-wallet:publish_mission` stays for
   publishing later: it checks the draft can be published and shows a card
   with the page. A refusal says what is missing (a completed trial of the
   current content, a trial that paid, an Owner's or Admin's approval of what
   the draft loosens). Publication may lower the unit price and the run envelope
   to the cost the trial observed: do not adjust them yourself.
   To drop a draft, `agent-wallet:discard_mission_draft`.

While a draft v2 is being tuned, the published v1 keeps running.

### Optimize an existing mission

When the user wants a mission to cost less, or to use other sources:

1. Read the mission (`agent-wallet:get_mission`) and the `versionStats` entry
   of its published version: `bySource` says which source costs what, in amount
   and in share (`shareBps`). Tell the user which source weighs what; a
   `basis` of `trial` means the version only ran as trials.
2. Look for an alternative (`agent-wallet:discover_x402_services`,
   `agent-wallet:x402_info`): the price of one call, read in the catalogue or
   from the seller.
3. Open the draft right away with `agent-wallet:update_mission`, without asking
   for agreement and without asking about amounts: the draft is the proposal,
   the user corrects it in chat. The « create right away » rule holds for a
   change as for a creation.
4. Ask the trial right away, wait for the decision, execute, deliver the result,
   then `agent-wallet:complete_mission_run` last: its card compares the unit
   cost of the run with the published version. Write nothing after it.
5. A trial that paid nothing proves nothing: say so in one sentence before the
   end-of-run card.

### Run it

A mission may have several runs active at once, started by other
conversations or other agents. Only touch the runs you started in this
conversation: never log progress on, complete or abandon another one (its work
and its results are elsewhere). Start your own run and leave the others alone.

1. `agent-wallet:start_mission_run` with the mission; optionally `units` (unit
   tokens such as ids) or `unitCount`; it may exceed the mission's estimate.
   It returns at once with a run id: `active`, or `pending_approval` in
   `on_demand` mode, then a card shows it to the user, who approves it in the
   Inbox. Call `agent-wallet:wait_for_mission_run` with the `runId` until the
   decision: do not ask the user to tell you. Once active, execute without
   asking again.
2. Pay with `agent-wallet:x402_pay_in_mission`, passing the run id as
   `missionRunId` (required). `agent-wallet:x402_pay` refuses a `missionRunId`. The run is the envelope a human validated for the task: each
   payment counts against the run envelope. Inside a trial and an on-demand
   run the approval threshold is lifted; inside an automatic or frequency run it
   still applies, and a payment above it waits for an operator: the tool then
   returns the approval link in text. Do not attach a payment to a run it does
   not serve: the server cannot tell, so the user relies on you for the right
   run. This tool shows no card. From the command line the same call is
   `keyban wallet x402-pay-in-mission --mission-run-id <runId>`. Without a run id a payment is evaluated
   under the wallet policy alone, unless the policy requires a mission
   (`policy/mission-required`).
3. Record progress with `agent-wallet:log_mission_progress` (`unitsDone`,
   idempotent, or `unitsDoneCount`, and a `note`); on a mission without unit,
   log a `note` only, as a done count is refused. `agent-wallet:get_mission_run`
   returns what is spent and left and the units remaining: after an
   interruption, read it and continue from the remaining units.
4. When done, deliver the work result first, then call
   `agent-wallet:complete_mission_run`: its card ends the message.
   `agent-wallet:abandon_mission_run` withdraws a run still waiting for
   approval.

Refusals of `agent-wallet:start_mission_run`:

- `MISSION_RUN_FREQUENCY_REACHED` (409): the wallet already started as many
  runs as the mission allows in the current period. `params.retryAt` (ISO 8601,
  UTC) is when it may start again. Do not retry before; tell the user when.
- `MISSION_RUN_LIMIT_REACHED` (409): the mission limits the simultaneous runs
  per wallet and this wallet reached it. Finish one of your own runs first; if
  the others are not yours, tell the user and stop.
- `MISSION_RUN_PENDING` (409): `on_demand` mode, a run of this mission on this
  wallet already waits for approval; one request waits at a time. If you
  started it, keep calling `agent-wallet:wait_for_mission_run` on it, or
  withdraw it with `agent-wallet:abandon_mission_run` if you no longer need it;
  otherwise tell the user a request already waits and start again once it is
  approved, declined or expired. Do not retry in a loop.
- `MISSION_NOT_PUBLISHED` (409): nothing is published yet (ask a trial) or the
  mission is archived.
- `MISSION_RUN_WALLET_OUT_OF_SCOPE` (403): this wallet is outside the mission's
  sharing.
- `MISSION_RUN_OUT_OF_MISSION` (422): the run does not fit the mission; read
  the error, then start a run that fits or tell the user.

A run that no longer fits cannot be edited: start another one. A run that goes
over its budget, its destinations or its deadline is refused with a `policy/…` reason (below). A payment above the wallet's
approval threshold in an `auto` or `frequency` run waits for an operator in the
Inbox, who may allow it for the next runs of the mission. Stopping an active
run is a human decision, in the dashboard.

`agent-wallet:list_missions` and `agent-wallet:get_mission` return the
statistics (runs by status, total spent,
observed price per unit next to the target) and the limits currently blocking a
start, with their `retryAt`. `agent-wallet:list_mission_runs` and
`agent-wallet:get_mission_run` read the runs of this wallet.
`agent-wallet:list_runs_of_mission` lists this wallet's runs of one mission.
`agent-wallet:list_mission_run_payments` pages every payment of a run beyond the
50 most recent ones that `get_mission_run` carries.

## When the policy refuses

A refusal carries `policy/…` reasons. Report the reason in plain words and drop
that payment.

| Reason | Meaning | What the user can do |
|---|---|---|
| `policy/amount-exceeded` | above the per-payment cap | raise the cap on the wallet page |
| `policy/budget-day-exceeded`, `-week-`, `-month-` | the period's budget is used | wait, or raise the budget on the wallet page |
| `policy/budget-application-month-exceeded`, `policy/budget-organization-month-exceeded` | the monthly budget of the application (or of the whole organization) is used up: every wallet below it spends from it together, not only this one | wait for the next month, or ask an Owner or Admin to raise it: the application budget on the Budget page of the application, the organization one by an Owner only (Global Budget page); never split the payment |
| `policy/budget-application-free-share-exceeded`, `policy/budget-organization-free-share-exceeded` | this wallet has no monthly budget of its own and shares what the application (or the organization) keeps unallocated, the free share. Other wallets' reservations are untouchable, so it can run out while the budget above still has room | tell the user the free share is used; do not retry or try another wallet to get round it. The user gives this wallet a monthly budget of its own (wallet page, Spending rules → Edit → Monthly budget (capped)) or asks for a larger one, which may need an Owner to raise the organization; never split the payment |
| `policy/budget-currency-mismatch` | the wallet policy is in another currency than its organization's budgets, so they cannot be compared: no payment goes through until that is fixed | do not retry; tell the user an Owner or Admin must put the wallet policy in the organization currency (wallet page, Spending rules → Edit) |
| `policy/recipient-…`, `policy/domain-…` | destination not allowed at some scope | the user changes the destination rule; you change it through the admin tools only if they ask you to |
| `policy/mission-required` | this wallet only pays inside a mission run, and the payment named none | pay inside a run of the mission this task belongs to: start one with `agent-wallet:start_mission_run` if none is active, or ask the user which mission it is; if no mission is published for the task (`MISSION_NOT_PUBLISHED`), tell the user a person publishes one in the dashboard, or an Owner or Admin turns off the requirement; never start a run of an unrelated mission to get the payment through; do not retry without a run |
| `policy/mission-run-not-found` | the run id is unknown or belongs to another wallet | check the id with `agent-wallet:list_mission_runs`; do not guess another |
| `policy/mission-run-not-active: <status>` | the run is not active: `pending_approval` (an operator has not approved it yet), `declined`, `abandoned`, `cancelled` or `completed` | tell the user the status; wait for approval or start a new run (Missions, above); never reuse an ended run |
| `policy/mission-run-not-active: expired` | the run passed its deadline | start a new run if the task continues |
| `policy/mission-run-not-active: currency_mismatch` | the wallet's policy currency changed after the run started, so the run envelope no longer matches | do not retry; the user must recreate the mission in the new currency and start a new run |
| `policy/envelope-exceeded: … (<key>)` | the payment would take the spent total above a cap: the key is the run's id | report which one; finish or abandon the run, or ask the user for a mission with a larger run envelope; never split the payment |
| `policy/domain-mission-not-allowed: <METHOD host/path>` (x402), `policy/recipient-mission-not-allowed` (transfer) | the destination is not among the mission's sources (or recipients); for x402 the whole `METHOD host/path` is compared | pick a service the mission names, with the method and path it names; to add one, update the mission with `agent-wallet:update_mission`, play a trial, and the user publishes the new version |
| `policy/intent-in-flight` | an earlier transfer is still pending | wait for it, or cancel it with `agent-wallet:cancel_intent` |
| `policy/emergency-stop` | the wallet is paused, by an operator or by the end of the free trial | an operator resumes it on the wallet page; once the free trial has ended, upgrading the plan resumes the wallets it paused |
| `policy/transaction-quota-reached` | the organization's monthly transaction quota (its plan) is used up — for every wallet of the organization, until the 1st of next month (UTC) | do not retry; ask an Owner or Admin to upgrade the plan, or on a plan that allows it, allow billed overage in Billing → Usage (Free plan: only an upgrade) |
| `policy/missing` | the wallet has no policy (403 at signing) | ask the user to open the wallet page; do not retry |
| `policy/x402-no-exact-accept` | the seller only offers an x402 payment scheme the wallet cannot settle yet (e.g. `upto`) — a current limit of the wallet, not a budget problem | do not retry; pick another provider and tell the user |
| `policy/x402-…` | the seller's x402 offer cannot be paid (unreachable, malformed, invalid recipient, wrong asset or chain, above `maxAmount`) | pick another provider |
| `policy/terms-not-accepted` | the organization has not accepted Keyban's terms yet; the welcome offer can't pay until then | ask the user to accept the terms in the Keyban dashboard (the welcome flow shows them), then retry; do not suggest funding the wallet for this |

A destination refused with `mission` as scope is the mission's list; with
`wallet`, `application` or `organization`, it is that rule.

Never split a payment into smaller ones to stay under a cap or the approval
threshold, and never route a payment around a destination rule.

## Troubleshooting

- The agent wallet MCP shows `setup_instructions`: it is not configured, an
  entry of the wallet's file being missing or invalid (`KEYBAN_NETWORK` is one:
  never invent a value). Call it, then send the user to the dashboard's `Set up`
  line and follow the setup skill.
- `agent-wallet:api_status` checks that the Keyban API answers.
- Running the agent wallet MCP on Amazon Bedrock AgentCore (beta): see the
  package README.
- The wallet's file, `$XDG_CONFIG_HOME/keyban/wallets/<wallet id>.json`
  (`~/.config/keyban/wallets/<wallet id>.json` by default, mode 600), holds the
  API key and, once the first wallet call has made it, the key share. Keep it
  like a password: any program running as the user can read it and run
  `keyban`, and any agent with access to it can ask Keyban to pay from the
  wallet within the policy. Before the agent's first connection the file also
  holds the invitation, which lets whoever uses it first register their own
  key. Once the agent's first key is registered, at its first connection,
  Keyban cannot add, replace or remove a signer of the wallet, and no wallet
  tool or admin tool changes the agent's key. Keyban's admin key can
  upgrade the agent wallet's contract, and an upgrade can change any of its
  rules. Every upgrade is public on the blockchain.
- If the key share or the API key may have leaked, ask the user to pause the
  wallet now with the emergency stop, then to take the funds out as
  https://docs.keyban.io/solutions/agent-wallet/security/agent-wallets.md#moving-the-funds-out-of-a-wallet
  describes. Each of its steps is the user's to ask for, as in "Limits belong
  to the user"; the USDC balance leaves with
  `keyban wallet transfer-usdc`, which the user runs: no wallet tool sends USDC. Pausing alone does not revoke the wallet's API key. What a
  leak gives, and what to do:
  https://docs.keyban.io/solutions/agent-wallet/security/agent-wallets.md#what-a-leaked-credential-gives-an-attacker.
- A wallet's file lost once the agent's first key is registered cannot be
  recovered, by anyone, Keyban included. Lost before, it can be replaced:
  https://docs.keyban.io/solutions/agent-wallet/security/agent-wallets.md#where-the-agents-share-lives.
- The key share stays on the machine that generated it: reinstalling the wallet
  there works, installing it on another machine is refused (`SIGNER_DKG_ALREADY_COMPLETED`).
- A payment fails with `FUNDING_SIGNED_BY_SERVER`: this agent wallet MCP is too
  old to pay it. Ask the user to update it.
- A payment fails with `FUNDING_UNAVAILABLE`: `agent-wallet:x402_pay` already
  evaluated it again once. Tell the user Keyban cannot pay this payment for
  now; do not retry.

## Links

- Install a wallet on a machine (setup skill): https://docs.keyban.io/.well-known/agent-skills/keyban-agent-wallet-setup/SKILL.md
- Give wallets to the agents a user builds (integrate skill, for a coding agent): https://docs.keyban.io/.well-known/agent-skills/keyban-agent-wallet-integrate/SKILL.md
- Agent wallet overview: https://docs.keyban.io/solutions/agent-wallet/introduction.md
- Compatible agents: https://docs.keyban.io/solutions/agent-wallet/introduction.md#compatible-agents
- Security model: https://docs.keyban.io/solutions/agent-wallet/security.md
- Shared key and leaked credentials: https://docs.keyban.io/solutions/agent-wallet/security/agent-wallets.md#what-a-leaked-credential-gives-an-attacker
- CLI, MCP and API (the ways in, and the sign-in of the admin tools): https://docs.keyban.io/solutions/agent-wallet/cli-mcp-api.md
- Admin tools: https://docs.keyban.io/solutions/agent-wallet/reference/admin-mcp-tools.md
- Agent wallet MCP tools: https://docs.keyban.io/solutions/agent-wallet/reference/wallet-mcp-tools.md
- Refusal reasons: https://docs.keyban.io/solutions/agent-wallet/reference/refusal-reasons.md
- Dashboard: https://admin.keyban.io
- Pricing: https://www.keyban.io/en/pricing/agent-wallet/
- Support, for anything this guide does not settle (a plan, a wallet that
  cannot be created): support@keyban.io
- Agent wallet MCP package: https://www.npmjs.com/package/@keyban/cli
