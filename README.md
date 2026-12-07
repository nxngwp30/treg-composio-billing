# treg vs composio: which fits your agent, what do you actually pay, and can you run both? (billing, triggers, SDKs, and the early-access catch)

treg and composio both hand an agent tools through a remote MCP server, and they charge for completely different things. treg sells paid data: SEO and SERP metrics, backlinks, people and company enrichment, social profiles, ad libraries, web search and scraping, image, video and voice generation, from 4,200+ tools across 141 providers on treg's own vendor accounts, billed at each provider's rate from a prepaid team balance with 0% markup and a $1.00 starting credit. composio sells actions inside your users' own accounts: Gmail, Slack, Salesforce, HubSpot and 1,000+ other apps, through managed OAuth, with realtime and polling triggers, sold as plans with monthly call allowances.

Your agent can mount both at the same time; treg's own comparison says as much, and it's the setup most teams with a real workflow end up with. What follows is the part that decides it: what each one meters, what the bill looks like, and the limits that rarely make it into comparison posts.

> **Pick treg** if the agent needs keyword volume, backlinks, work emails, social profiles, ad-library data or generated media, and you don't want to open an account at every vendor. No plans, no seats, 0% markup, $1 credit to start.
>
> **Pick composio** if the agent has to send the email, update the CRM or react to a Slack message inside each end user's own account, and you need triggers plus SOC 2 Type II paperwork.
>
> **Pick both** if the agent researches with paid data and then acts on it in someone's SaaS account.
>
> 👉 [Start with the $1 treg credit, no card required](https://go.treg.to/frvps)

## treg has no plans, so here's the billing table instead

Anyone looking for a treg pricing tier page won't find one. There is a prepaid team balance, and every catalog call draws from it at the provider's own published rate. That's the whole model, and it changes how you budget: there's no monthly ceiling to reason about, only how much you top up and how many calls you make.

| Line item | How treg handles it | What to watch |
| --- | --- | --- |
| Pricing model | Prepaid team balance. Each catalog call billed at the provider's own rate. No subscription, no seats. | Extra team members don't add cost; they add spend risk, which the caps below cover. |
| Markup | 0%, written into the terms. No top-up fee. | The number you see before the call is the number you pay. |
| Starting credit | $1.00, once per new verified account, no card. | Extra teams don't earn another credit. |
| Your own provider keys | Always take priority over treg's keys and are never metered. | X calls through treg's own X app are billed by X per use. |
| Connected accounts | Google Analytics, Search Console, Google Ads, Business Profile, Tag Manager, Meta Ads, TikTok Ads, Microsoft Advertising, Pinterest Ads, Snapchat Ads, YouTube, LinkedIn, Slack, X, TikTok, Instagram and Facebook Pages are not metered. | They sit on the same token as the paid catalog. |
| Spend controls | Team daily spend cap, per-call cost ceiling, per-member daily call caps, daily budgets per tagged customer (advisory). No per-key hourly or lifetime caps. | Per-customer budgets are guidance, not a hard block. |
| Team and records | Owner, admin, member and viewer roles, per-member tool access, an audit log with cost per call, and a balance ledger. | Useful when a client asks what an agent run cost. |
| Self-hosting | Code on GitHub under Apache 2.0 with added terms. Self-host for your own team; offering it to others as a hosted service needs permission. | Calling the hosted API from your own product is allowed. |
| Getting in | Remote MCP server (OAuth or token header), HTTP API, CLI, agent skill. No SDK. | [Open a treg account and claim the $1 credit](https://go.treg.to/frvps) |

One number to treat loosely: treg's own comparison page says 4,200+ tools across 141 providers, while third-party write-ups in November 2026 quoted 4,000 to 4,200 tools across 114 to 141 providers. The catalog includes tools your team registers itself, so the count moves. Plan around the specific providers you need, not the headline figure.

## treg vs composio side by side

| Dimension | treg | composio |
| --- | --- | --- |
| Paid data with no vendor account | Yes: SEO and SERP, backlinks, enrichment, social profiles and posts, ad libraries, scraping, media generation. | Partial, through Instant Tools, which is off by default: search, scraping and maps from providers such as Serper, Tavily, SerpApi, Firecrawl and Exa. SEO metrics, enrichment and ad data aren't listed. |
| Actions inside a user's own app accounts | Writes in your connected accounts (ad changes, Slack messages, social posts) plus any API your team registers. | The core of the product: per-user connected accounts through managed OAuth in 1,000+ apps. |
| Triggers | None. No scheduled workflows; the agent runs the steps itself. | Realtime and polling triggers, with event signing and retries. |
| Connection surface | Remote MCP, HTTP API, CLI, agent skill. No SDK. | Remote MCP, REST API, TypeScript and Python SDKs, CLI, one-click plugins. |
| Bring your own keys | Yes, and your key always wins and is never metered. | Yes, via your own OAuth app or API keys; your key takes priority over Instant. |
| Open source / self-host | Apache 2.0 plus added terms, self-host for your own team. | SDKs under MIT; platform self-hosting through Enterprise. |
| Compliance | SOC 2 Type II and ISO 27001 could not be verified in public documentation. Encrypted credentials, team access controls and OAuth token refresh are documented. | SOC 2 Type II and ISO/IEC 27001:2022, zero data retention and SSO on Standard and Enterprise, SCIM on Enterprise. |

## The money: two meters that don't compare

treg's bill is provider rate × calls. Nothing else. If your agent makes 5,000 paid-data calls a month, you pay 5,000 times whatever each routed tool charges, from the balance, with no plan fee and no per-seat fee. treg shows each tool's rate, where the rate came from and the date it was checked, before the call runs, which is more useful for forecasting than a subscription tier.

composio runs two separate pricing lines, and this is where people budget wrong. The developer platform and the "For You" product for individuals and teams are not the same price list, and blog posts quote one while linking to the other.

| Line | Plan | Price | What's included |
| --- | --- | --- | --- |
| Developer platform | Hobby | $0 | 100,000 tool calls a month, 3 members, hard-capped |
| Developer platform | Pro | $29/month | 100,000 tool calls, $29 of monthly usage credit that expires, $0.0003 per call past 100,000, unlimited members, spend caps |
| Developer platform | Enterprise | Custom | Higher limits, SSO, SCIM, customer-managed keys, MSA, DPA and BAA |
| For You | Free | $0 | 10,000 app tool calls a month, up to 3 members |
| For You | Standard | $18 per seat/month, listed as coming soon | 10,000 calls per seat, pooled, $18 credit per seat each month, extra calls $0.005, Firewall, SSO, zero data retention |
| For You | Enterprise | Custom | SCIM, audit logs, SIEM log streaming, deployment in your own cloud |

The gap between 100,000 calls at $0.0003 and 10,000 calls at $0.005 is a factor of ten on both the allowance and the overage rate. Both sets of numbers appear on composio's own pages, attached to different products. Confirm the allowance on the checkout page you're actually buying from before you model anything.

Instant Tools are billed on top of whichever plan you're on: each call is charged at that tool's published provider rate, in credits, from a prepaid balance. Rates vary by unit, per request, per successful lookup, per record returned, per audio minute, and return values can be estimates. So the honest cost comparison for a data-heavy agent is treg's "provider rate, 0% markup, no plan" against composio's "plan fee plus Instant credits at each tool's rate". If your calls are mostly data lookups, the plan fee buys you nothing; if they're mostly app actions, treg can't do the job at all.

One asymmetry worth knowing before you hand an agent a paid catalog: composio lists spend caps on Pro, while its Instant documentation is described as saying Instant spend can't be capped by dollar amount. treg's caps are ceiling-based, including a per-call cost ceiling, but there's no per-key hourly or lifetime cap, so a runaway loop is contained by the daily cap, not eliminated.

## Five treg limits that decide real projects

**No triggers and no scheduled workflows.** The agent runs the steps. If your product needs "a new support email starts a run" or "check the ad library every morning at 7", you build the scheduler and the polling loop yourself. composio ships triggers with signing and retries; treg's equivalent is your cron job.

**No SDK.** There's an HTTP API where method, path, query and body reach the provider unchanged, a CLI, an agent skill and the MCP server. No TypeScript or Python client. For an MCP-first agent that's fine; for a product where every developer writes tool calls by hand, it's real friction.

**Per-customer connection management isn't documented.** If you're building a multi-tenant product where each customer connects their own Gmail or HubSpot, composio's per-user connected accounts, hosted Connect Link and white-label OAuth are the feature you're buying. treg's credential story is a hosted team registry, plus OAuth refresh for the accounts your team connects.

**Provider failover is on you.** The catalog lets an agent search and compare providers on price, speed and success rate, but the current API documentation says the caller selects the provider and handles switching to another one after a failure. Nothing reroutes automatically.

**The hosted service is early-access, with no uptime commitment.** treg's hosted terms describe an early-access offering and don't include a formal SLA. If an agent run failing at 2am costs you money, that's a contract question you can't currently answer with treg. SOC 2 Type II and ISO 27001 certification also couldn't be verified in public documentation.

None of these are dealbreakers for internal agents working off team-managed credentials on a schedule you control. All five matter if you're putting the thing in front of customers.

👉 [Check treg's current balance terms and start with $1](https://go.treg.to/frvps)

## When composio is the better answer

composio wins on three things treg doesn't try to do. The first is per-user execution at scale: each end user authorizes their own Gmail, Slack or HubSpot, and the agent acts inside those accounts rather than a shared team credential. The second is event-driven work: app triggers let a new message or record start a task, with delivery, signing and retries handled for you. The third is procurement. SOC 2 Type II and ISO/IEC 27001:2022, zero data retention and SSO on Standard and Enterprise, SCIM on Enterprise, BAA available on the platform's Enterprise tier, plus VPC or self-hosted deployment. If a security review is standing between your agent and production, that list is the reason to pick composio even at a higher per-call price.

Two caveats on composio's side. Firewall, the feature that screens outgoing calls and incoming results for things like prompt injection, is marked experimental, needs configuration, is priced separately and isn't on the Free plan, so don't treat it as a default safety net. And the platform's maturity numbers, more than 1 billion tool calls and 1 million connected accounts, describe the integration platform; Instant, the paid data catalog that competes with treg, is newer, and composio's own write-up notes that published customer stories don't establish those customers use Instant.

## Running both is the common setup, not a hedge

Both are remote MCP servers, so one agent can hold two connections with separate credentials and separate balances. A workable split for a sales-research agent:

1. treg pulls keyword volume for the prospect's category, finds a work email through an enrichment provider, and grabs the competitor's current ads from an ad library.
2. composio writes the enriched record into HubSpot, drafts the Gmail follow-up in the rep's own mailbox, and posts the summary to the deal channel in Slack.
3. A composio trigger on the reply starts the next run; treg supplies fresh data when it does.

You end up paying two bills, which is the honest cost of not forcing one tool to do both jobs. Keep the data calls on treg's balance with a daily cap, and keep the app actions on composio's plan allowance.

## FAQ

**Is treg cheaper than composio?**
For pure data calls, treg's structure usually is: provider rate, 0% markup, no plan fee, no seats, and your own keys and connected accounts are never metered. For app actions, treg isn't in the comparison, because it doesn't send the email or update the CRM. The two only stack up against each other on paid data, and there composio's Instant charges each tool's published rate from credits on top of a plan.

**Can I bring my own API keys to both?**
Yes. treg's own key always wins over its shared keys and is never metered, with the exception of X calls made through treg's own X app, which X bills per use. composio supports your own OAuth app or API keys, and your key takes priority over Instant.

**Does treg have triggers?**
No. No triggers, no scheduled workflows. The agent executes the steps, and you own the scheduling.

**Is there a free trial?**
treg gives $1.00 of credit once per verified account, no card. composio gives a $2 starter credit and free plans on both product lines, with allowances that differ between them.

**Can I self-host treg?**
Yes, from the GitHub code under Apache 2.0 with added terms, for your own team. Offering it to others as a hosted service requires permission; calling the hosted API from your own product with your own billing layer doesn't.

**Does treg have SOC 2 or ISO 27001?**
Not verifiable in public documentation as of late 2026. Encrypted credentials, team access controls and OAuth token refresh are documented; certifications aren't.

## The rule to take away

If the agent's job is to fetch paid data (SEO metrics, backlinks, work emails, social profiles, ad creatives, generated media) and you'd rather not maintain a dozen vendor accounts, treg is the cheaper and simpler layer: 0% markup, prepaid balance, $1 to start, and your own keys never metered. If the agent's job is to act inside each user's own apps, with triggers and a SOC 2 report, composio is the one with the features and the paperwork. If it does both, mount both.

Two things to confirm before money moves. On treg, read the early-access terms and set the team daily cap plus a per-call ceiling before you point an autonomous agent at the catalog, since there's no uptime commitment behind the hosted service. On composio, note which product line you're buying, because the free allowance and overage rate on the developer platform and the For You plans differ by an order of magnitude, and only the checkout page tells you which one you're on.

👉 [Start with treg's $1 credit and see per-call rates before you spend](https://go.treg.to/frvps)
