# What you can ask

You do not need to specify tool names. Ask a question about your seller account, and the
assistant selects the relevant tool. The examples below are common seller questions grouped
by task.

---

## How am I doing?

- *"How were sales last month?"*
- *"Compare this week to last week."*
- *"What's my average order value this quarter?"*
- *"Show me daily sales for the last 30 days."*

The assistant answers from your account data, including paid orders, items, sales, profit,
average order value (AOV), visits and funnel steps between a visit and a paid order.

## Where are my sales coming from?

- *"Which countries are growing fastest for me?"*
- *"Do people buy more on mobile or desktop?"*
- *"Which of my stores made the most money this month?"*
- *"Which ad campaign actually converted?"*

## Chasing a specific order

- *"Find the order for maria@example.com."*
- *"What's the status of order SP-12345?"*
- *"Any cancel requests waiting on me?"*
- *"Were there refunds this week, and why?"*

## Money

- *"What's my balance?"*
- *"How much have I earned this month?"*
- *"When was my last payout and what state is it in?"*
- *"Break down my transactions by type for October."*

## Products and campaigns

- *"Which products sold best this month?"*
- *"List my active campaigns."*
- *"Show me campaign 'summer-tee'."*
- *"Deactivate these three campaigns."* — previews the change by default and applies it when
  confirmation is set
- *"Create a regular campaign with this design on a hoodie and a mug in my main store."*
- *"Take these campaigns off the Summer collection."*

## What should I do today?

- *"What should I do today?"*
- *"Which promotions performed best this month?"*
- *"How many orders used the code SUMMER10?"*
- *"Which season or holiday should I prepare for?"*

## AI image effects

- *"List my AI image effects."*
- *"Create an effect that turns a pet photo into a watercolor portrait, and test it on this photo."*

AI image effects are available on accounts where they are enabled. Changes preview by default.

## Orders and fulfillment

- *"Which orders are waiting for a design?"*
- *"Upload this print file for that order and approve it."*
- *"What would it cost to fulfill a black hoodie, size L, to Germany?"*
- *"Place a fulfillment order for this design to this address."*

## Stores

- *"Create a new store on the sub-domain mybrand."*
- *"Connect shop.example.com to it, and tell me the DNS record to add."*
- *"Clear the cache of my main store."*

## Team accounts

- *"Which accounts can I use?"*
- *"Switch to the account of Maria's store."* — a team member's calls then run on that account, within their team permissions

## Storefront blog

- *"What blog posts do I have on store X?"*
- *"Write a post about caring for printed hoodies and publish it to my main store."*
  — previews the target, state, slug and body size by default, then saves when confirmation is
  set

Write tools that use confirmation preview the proposed change by default. Starting and confirming an artwork upload write on the first call. Tools that change something already there are marked
`destructiveHint`. A compliant client prompts before applying a change, but the server does
not require a separate human confirmation round trip. A client
configured for automatic approval can submit confirmation on its first call.

---

## Getting better answers

**Name the window.** "Last month" and "the last 30 days" cover different periods and can
produce different results. The assistant uses your account timezone.

**Name the store** if you have several. Otherwise, the result covers all of them.

**Ask for the reason, not just the number.** "Sales dropped last week; what changed?" asks the
assistant to compare periods, countries, devices and stores to identify where the decline
occurred.

**Check the account first if you have more than one.** Ask *"Which account am I connected
to?"* before requesting account data. This check takes a second and helps avoid querying the
wrong account.

---

## What it will not do

- Show you the data of a seller who has not added you to their team, platform totals, or anything staff-only.
- Request a payout or transfer money.
- Apply a confirmation-based write without confirmation set. Without confirmation, the tool returns a preview.
  With automatic client approval, confirmation can be supplied on the first call.
- Delete an order, a customer or a store, or a campaign that is active or has orders.
