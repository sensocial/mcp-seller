# Tool reference

The connector serves 77 tools: 46 read-only and 31 that write. Tools shown by your client depend on the server version and your account permissions. 28 of the write tools use confirmation: called without it they preview the proposed change, and they apply it only when confirmation is set. The two artwork upload tools write on the first call, and switching account changes which account the session acts on, with no preview.

Read-only tools advertise `readOnlyHint`. Write tools advertise `readOnlyHint: false` and indicate destructive actions with `destructiveHint` (24 of the write tools). Review previews in your client before applying changes.

Every tool is filtered server-side to the seller account the session is acting on: the account you signed in with, or, for a team member, the account chosen with **Switch seller account**.
References to "your" data below mean data filtered by the backend, not by the assistant.

---

## Sales & analytics

| Tool | What it returns |
|---|---|
| Sales overview | Headline KPIs for a window: paid orders, items, sales, profit, AOV, visits, funnel events, refunds, plus live balance; optionally compared with the window before it |
| Sales chart | Daily time series for sales, visits and each funnel step |
| Sales breakdown | Sales, orders and profit split by one dimension: country, device, store, product, or ads campaign, source or medium |
| Campaign sales | Your best-selling campaigns for a window, and totals for every campaign whose title contains a keyword |
| Campaign funnel by day | Views, add-to-carts, checkouts, orders, items and sales per day for up to 30 of your campaigns, so an ad set can be matched against the store day by day (up to 62 days per call; about the last 6 months) |
| Promotion performance | How your promotions (discount codes, store-wide sales) performed in one window: orders, items, sales, profit, discount and average order value per promotion, and the share of paid orders that used a promotion |
| Today's actions | What to do today, as on the dashboard: campaigns that are rising, campaigns with traffic but low conversion, shopping events with no promotion running, and seasons to prepare |
| Upcoming shopping seasons | Seasons and holidays worth preparing for, from the dashboard Calendar: dates, when the preparation window opens, and design and selling ideas |
| Contest SenPoints | Your points in the latest SenPrints contest, its reward tiers and how far the next tier is |

> Your campaigns can be cross-listed on the marketplace and on stores you do not own. Those
> rows are combined in an anonymous **"Other"** bucket. Your figures are included, but the
> other party's store identity is not returned.

## Orders

| Tool | What it does |
|---|---|
| Search orders | Your store orders or fulfillment orders, filtered by status, payment, fulfilment, customer email, order number, store, campaign or date |
| Get order | One order by id or order number, with its line items |
| Get order visit log | The storefront journey that ended in one of your orders: pages viewed, clicks, where the session stopped |
| Search cancel requests | Cancel requests on your orders |
| Search abandoned orders | Unpaid carts, with what the buyer was about to pay and which recovery messages were sent |
| Search orders waiting for a design | Orders whose lines wait in `designing` because a custom campaign launched without print files |
| **Upload a design for an order line** | **Writes.** Sets the print file for one print space of a waiting line; it also applies to later orders of that product |
| **Approve the designs of an order** | **Writes.** Releases a waiting order to fulfilment. A product printed on more than one print space is charged its extra print cost to your SenPrints balance |
| **Create fulfillment order** | **Writes.** Places one fulfillment order that SenPrints prints and ships to the address given. Payment for it happens in the seller dashboard |

The fulfillment-order preview resolves each line against the catalog and reports the variant,
an indicative base cost, and every blocking error or warning before anything is created.

## Artwork & catalog

| Tool | What it does |
|---|---|
| Search the SenPrints product catalog | Products you can sell or fulfill, by product type or name, with their lowest base cost |
| Read one SenPrints catalog product | Base cost per region and variant, shipping cost and time, print file sizes and print spaces |
| List campaign templates | Blank products a campaign can be sold on, with print spaces and the accepted price range |
| Search fulfillment media | Artwork and mockups already in your media library |
| **Start an artwork upload** | **Writes.** Reserves a path in your storage and returns a 30-minute upload link, so the file never passes through the chat |
| **Confirm an artwork upload** | **Writes.** Checks the uploaded file arrived and is fit to print, then adds it to your media library |

## Campaigns

| Tool | What it does |
|---|---|
| Search campaigns | Your campaigns, filtered by status, keyword, store, type or created date |
| Get campaign | One campaign by id or slug, including its pricing and cost fields |
| Preview a campaign for a country | What a buyer in one country sees: price and currency per variant, whether it can be bought there and why not, and the shipping methods and fees the checkout offers |
| Get bulk campaign processes | Your Bulk Campaigns rows with their Process ID, status (pending, processing, completed, failed, stopped, duplicate) and the reason when one did not complete |
| **Set campaign status** | **Writes.** Switches campaigns between active and inactive |
| **Take campaigns off a collection or store** | **Writes.** Removes the listing links; the campaigns stay active and keep their URL |
| **Create custom campaigns** | **Writes.** Up to 20 campaigns per call from your own mockup photos |
| **Create all-over-print campaigns** | **Writes.** Up to 20 campaigns per call, one design printed over the whole product |
| **Create regular campaigns** | **Writes.** Up to 20 campaigns per call, print designs placed on products the way the dashboard editor places them |
| **Create an express template** | **Writes.** The product set (templates, prices, colors) that express campaigns sell |
| **Create Custom Name campaigns** | **Writes.** Up to 10 per call from your Photoshop (PSD) file, with name text that buyers replace on the storefront. Only on accounts allowed it on the dashboard (beta) |
| **Create express campaigns** | **Writes.** Up to 20 campaigns per call from one express template, one design each |
| **Create Layerkit campaigns** | **Writes.** Create campaigns from your Layerkit templates for buyer personalization. |
| **Edit campaigns** | **Writes.** Up to 20 per call: title, description, slug, collections, stores, end time and countdown, tracking pixels, marketplace listing and default product, as on the dashboard’s campaign edit page |
| **Edit campaign products** | **Writes.** Up to 20 campaigns per call: price within the template’s range, compare-at price, colors, default color and options, as on the dashboard’s pricing tab |
| **Change campaign designs** | **Writes.** Up to 20 campaigns per call: new or removed designs and mockups, and products that need artwork, where the dashboard allows it. A launched regular campaign is sent back to draft first, as the dashboard’s “Edit design” does |
| **Manage a campaign’s discount codes** | **Writes.** Lists, creates, edits, switches on or off and removes the discount codes of one campaign. Only a code that has not been used can be edited or removed |
| **Duplicate campaigns** | **Writes.** Up to 20 per call, into new draft campaigns, optionally with copies of the designs. Every copy counts against the 24-hour campaign limit |
| **Delete campaigns** | **Writes.** Up to 50 per call. Only draft or inactive campaigns with no orders, and not express templates. A deleted campaign leaves the storefronts and cannot be restored |

Without confirmation, every campaign write returns a preview listing exactly what would be
created or changed, and anything refused because it does not belong to you or fails a check
(price range, print size, trademark). Batch creation sends the preview's hash back on
confirmation, so a confirmed call cannot create something different from what was previewed.
Only **Delete campaigns** removes a campaign, and only a draft or inactive one with no orders.

## Collections

| Tool | What it does |
|---|---|
| Search collections | Find your collections or read their campaigns, SEO and banners. |
| **Manage collections** | **Writes.** Create, edit or remove a collection you own. |

## AI image effects

| Tool | What it does |
|---|---|
| Search AI image effects | Your AI image effects (the instruction that restyles the photo a buyer uploads to a Custom Personalized campaign), one effect in full, or the result of a test run. Only on accounts where AI image effects are enabled |
| **Manage AI image effects** | **Writes.** Up to 10 per call: create, rename, rewrite the prompt, set reference images, run a test on a sample photo, or delete an effect. The buyer pays an AI fee per item. Only on accounts where AI image effects are enabled |

An AI image effect restyles the photo a buyer uploads to an Image option of a Custom Personalized campaign. Deleting an effect stops campaign options that still use it from restyling buyer photos.

## Product reviews

| Tool | What it does |
|---|---|
| Search product reviews | Your product reviews, newest first, with where each came from (left by a customer or imported by you) and whether it can be edited |
| **Add a product review** | **Writes.** Adds one review that a real customer gave elsewhere to one of your campaigns. In beta, on accounts that use their own payment gateway |
| **Edit an imported product review** | **Writes.** Corrects one review you imported, such as a typo or a wrong country or variant. Reviews customers left after an order cannot be edited. In beta, on accounts that use their own payment gateway |

No review can be deleted by the connector; hide it on the dashboard instead.

## Customers

| Tool | What it returns |
|---|---|
| Search customers | Buyers who purchased from your stores, by name or email, store, country or order count |

This tool returns the same columns shown in the dashboard `/customers` list: name, email,
phone, country, city, state, store, and the number and value of orders placed **with you**.
Buyer credentials, payment-processor IDs and platform-wide totals are never returned. See
[Data & security](/data-and-security).

## Stores & team

| Tool | What it does |
|---|---|
| Search stores | Your stores, by keyword or status |
| Get store | One store by id, domain or sub-domain |
| List store custom domains | The custom domains on your stores and their activation state |
| Search team members | Members of your seller team, their role and which stores they may work on (account owner only) |
| **Create a store** | **Writes.** Opens a new storefront on a SenPrints sub-domain |
| **Update a store** | **Writes.** Tracking ids (Facebook pixel, TikTok, Google, Pinterest, Snapchat, Bing, Reddit, Quora, Klaviyo), default currency, theme, logo and featured collection. The preview shows each field before and after |
| **Clear a store cache** | **Writes.** Clears the storefront cache of one of your stores, as the dashboard’s “Clear cache” does, so recent changes show without waiting. Changes no store data; at most once every 5 minutes per store |
| **Add a custom domain to a store** | **Writes.** Attaches a domain you own and returns the DNS record to add; at most 5 per account per 24 hours |
| Get store UI widgets | Read the banners, collection grids and other widgets on a store’s pages. |
| **Set store UI widgets** | **Writes.** Replace the widget list of a store page. Widgets omitted from the list are removed. |
| List payment gateways | Read the account’s existing Stripe and PayPal gateway configuration and the stores that use it. Gateway secrets are excluded. |

The Facebook Conversions API token is not set or reported by the connector: set it on the dashboard. Marketplace connection tokens are never included, and webhook URLs are removed. On server versions that expose payment gateway settings, eligible sellers can assign an existing Stripe or PayPal gateway to a store’s checkout. The connector does not return gateway secrets or initiate a checkout payment.

## Money

| Tool | What it returns |
|---|---|
| Balance summary | Your current balance, billing totals grouped by type and status, plus a payout breakdown |
| Search transactions | Sales, commissions, payouts, fees, refunds and topups, including your payout history |
| Get payout | One payout by id |
| Search refunds | Payment-gateway refunds on your orders |
| Search topups | Your topup transactions |

Amounts are in USD, the platform settlement currency. Gateway response traces, payout
signatures and raw topup payloads are removed before a response is returned.

The connector can read balances and payouts. Payout requests, transfers and payment for fulfillment orders are handled outside the connector. Approving an order’s designs can charge extra print costs to your SenPrints balance.


## Blog & SEO

| Tool | What it does |
|---|---|
| Search blog posts | Your storefront posts, by store, keyword, category or published state |
| Get blog post | One post including its full HTML body |
| Search blog categories | Your categories, so a post can be filed correctly |
| **Create or update a blog post** | **Writes, and publishes to your public storefront** |

Without confirmation, **Create or update a blog post** previews whether it would create or
update a post, the resolved URL slug, target store, published state and body size. On update,
it retains the existing slug unless you provide a new one. All HTML is sanitised when saved,
so scripts and event handlers are removed from submitted content.

## Help center

| Tool | What it returns |
|---|---|
| Search SenPrints guides | Help center guides, seller policies and announcements matching your keywords |
| Read a SenPrints guide | One article in full, with its link |
| Read a SenPrints policy | A buyer-facing SenPrints policy in full or the paragraphs matching your words: shipping, return, terms of service, DMCA, privacy |

## Account

| Tool | What it returns |
|---|---|
| Who am I | The seller id, email, name, currency and timezone this session is bound to |
| List my seller accounts | The accounts you can work on in this session: your own, plus every seller that has added you as a team member, with your role there and which one is active |
| **Switch seller account** | **Writes.** Changes which account this session acts on, without reconnecting. It has no preview. Every later call runs on that account within your team permissions there |

Use **Who am I** first if you have more than one SenPrints account. A team member can list the seller accounts that added them and switch the session to one; calls then run on that account within the member's team permissions.
