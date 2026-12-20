# Marketdata App Free Tier: What the $0 Plan Includes, What the 30-Day Trial Leaves Out, and When $12/Month Beats Both (All 6 Plans Compared)

Market Data (marketdata.app) uses the word "free" for two different things, and mixing them up is the most common way people misjudge the service. The first is **Free Forever**: a real $0 plan with 100 API credits a day, standard endpoints, 24-hour delayed stock and options quotes, one year of history, and no credit card. The second is a **30-day trial of a paid plan** with 10,000 daily credits and premium endpoints, which does not include real-time data and quietly downgrades itself to Free Forever when the clock runs out.

Neither one gives you exchange real-time quotes. If that is what you came for, the cheapest route is a $30 monthly Starter subscription, refundable within two weeks.

> **Quick pick**
> - Zero budget, learning the API, a side project, or a spreadsheet that refreshes once a day → **Free Forever, $0 forever**.
> - Need earnings and other premium endpoints, or more than one year of history → run the 30-day trial, then take **Starter on annual billing at $12/month ($144/year)**.
> - Need real-time options chains or serious API volume → **Trader at $30/month on annual billing**.
>
> 👉 [Start on the free plan or open the 30-day trial](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## The word "free" covers two separate products

The distinction matters because the trial's two most important terms are buried in the pricing FAQ rather than on the plan cards: it excludes real-time data, and it never bills you when it ends.

|  | Free Forever | 30-day trial |
| --- | --- | --- |
| Price | $0, no expiry, no card | $0 for 30 days, no card |
| Daily API credits | 100 | 10,000 |
| Sheets formulas | 100 | 10,000 |
| Endpoints | Standard only | Premium included |
| Historical data | 1 year | 5 years |
| Stock & options quotes | 24-hour delayed | Delayed; **no real-time** |
| When it ends | Stays free | Automatically switches to Free Forever, no charge |

The trial runs at Starter-level limits, so it is effectively a month of the $30 plan for nothing. What it will not do is let you evaluate live quotes. Market Data attributes that to exchange rules that bar free trial access for individual, non-professional users. Anyone who signs up expecting to test real-time fills during the trial ends up disappointed, and that is a design decision, not an oversight.

## All six plans, side by side

Prices below are what the official pricing page shows today.

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| **Free Forever** | 100 Sheets formulas, 100 daily API credits, standard endpoints, 1 year history, 24h delayed stocks and options | $0 | Forever | [Open a free account](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Starter** | 10,000 formulas, 10,000 daily credits, premium endpoints, 5 years history, real-time stock quotes in Sheets, 15m delayed options | $30/mo, or $12/mo annual | Monthly or annual | [Start Starter](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Trader** | 100,000 formulas, 100,000 daily credits, premium endpoints, unlimited history, real-time stock and options | $75/mo, or $30/mo annual | Monthly or annual | [Start Trader](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Quant** | Unlimited formulas, 10,000 API credits per minute, premium endpoints, unlimited history, internal use | $125/mo | Monthly only, no annual | [Start Quant](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Prime** | Unlimited formulas, 100,000 API credits per minute, premium endpoints, unlimited history, internal use | $250/mo | Monthly only, no annual | [Start Prime](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Commercial** | Real-time stock and options, WebSocket streaming plus REST, tick-level data, commercial display license, no exchange fees, no per-user fees | $333/mo to start, then $666, then $999 | Quarterly, 14-day trial | [Talk to sales about Commercial](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Two structural details worth noticing. Quant and Prime bill per minute rather than per day, which changes what "volume" means: 10,000 credits a minute is a burst allowance for bulk jobs, not a daily cap. Commercial is the only plan that carries a display license, so it is the only legal option if the data ends up in front of your own users.

## What Free Forever actually does, and where it stops

The free plan is honest about its ceiling, and the official documentation lists four limits.

- **No 15-minute delayed feed.** Free accounts sit on 24-hour delayed data. The 15-minute tier that Starter gets for options does not exist here.
- **No real-time data of any kind.** Free accounts are pinned to the delayed feed and cannot request the live one.
- **No premium endpoints.** Fundamental data such as earnings and other corporate actions is closed off.
- **One year of history.** Anything older requires a paid plan, which goes to 5 years on Starter and unlimited on Trader and above.

How much those limits bite depends entirely on the job. Backtesting a daily-bar momentum rule over the last twelve months works fine on the free tier. Backtesting it over 2019 needs Starter. Pulling a symbol's earnings dates to time an entry needs Starter, because that is exactly the data the premium endpoints gate. Anything that reacts to today's price needs a paid plan.

One timing quirk applies even on paid plans: options data only rolls from delayed into historical at 9:30 AM ET on the next trading day, so yesterday's option chain is not queryable as history the moment the close prints.

## Is 100 credits a day enough?

The credit rule is the single most misread part of this pricing page. Each API request is usually one credit, but **if you ask for multiple tickers in one request, each ticker uses a credit**. A call for 20 symbols costs 20 credits, not one.

That reframes the free allowance: 100 credits is roughly 100 tickers per day, however you slice them into requests. It is not 100 calls of arbitrary breadth.

Three honest verdicts:

- **Single-symbol work fits comfortably.** Pulling daily candles for a handful of tickers, checking a quote, or refreshing a small watchlist a few times a day stays well under 100.
- **Light automation is borderline.** A 30-symbol watchlist polled once an hour is 30 credits per pass, so three passes exhausts the day.
- **Bulk scanning does not fit at all.** One pass over the S&P 500 costs 500 credits, five days of quota for a single sweep. That job belongs on Trader (100,000 daily) or Quant (10,000 per minute).

An unfiltered option chain is the other trap. Asking for every strike and expiry on an active underlying can burn a day's allowance in one request, so filter the strikes and expirations you actually need.

If your scripts sit in the single-symbol or small-watchlist category, the free tier is genuinely usable rather than a demo.

👉 [Create the free account and check the quota against your own scripts](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## The trial's real boundaries

Three terms govern the 30-day trial, and all three are confirmed on the official FAQ.

**Real-time is excluded.** Exchange rules block free trial access for non-professional users, so the one thing you most want to test is the one thing you cannot. Market Data's own advice: buy a monthly subscription, evaluate the live data, and if it disappoints, ask for a full refund within two weeks. That is a $30 bet with a stated refund window, which is cheaper than a year of guessing.

**The clock does not extend.** Thirty days, no renewal, no extension.

**Nothing is charged at the end.** No card is required to start, so there is nothing to charge. The account simply reverts to Free Forever, keeping the 100 daily credits. You only pay if you actively upgrade.

Once you are satisfied, upgrade to annual billing and the full 60% discount applies. If you start on Starter annual and later outgrow it, unused time on Starter is credited in full against the Trader upgrade, so starting small carries no penalty.

👉 [Begin the 30-day trial without a credit card](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## What each plan costs over twelve months

The plan cards show two numbers for Starter and Trader, and the gap is larger than most people assume.

| Plan | Monthly billing, 12 months | Annual billing, 12 months | Difference |
| --- | --- | --- | --- |
| Free Forever | $0 | $0 | — |
| Starter | $360 | **$144** | $216 saved |
| Trader | $900 | **$360** | $540 saved |
| Quant | $1,500 | not offered | — |
| Prime | $3,000 | not offered | — |
| Commercial | $5,994 in year one | then $11,988/year from month 13 | price steps twice |

Commercial's step-up is written into the contract terms rather than sprung on you: $333/month for months 1 through 6, $666/month for months 7 through 12, and $999/month from month 13 onward, billed quarterly throughout. Year one totals $5,994. From the second year you are at $11,988 annually, and that includes the commercial license with no exchange fees and no per-user fees added on top.

Quant and Prime have no annual option at all, so their $1,500 and $3,000 are already the full yearly cost.

👉 [Lock in Starter at $12/month with annual billing](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## Should you pay, and which plan?

Four decision rules cover almost everyone.

**Stay on Free Forever** if you are learning the API, building a side project, or running a spreadsheet that needs end-of-day prices. The 24-hour delay is irrelevant for daily-bar work, and the standard endpoints cover pricing data.

**Move to Starter at $12/month annual** when you need earnings and corporate actions, more than one year of history, or more than 100 credits a day. The 60% annual discount is what makes this tier interesting: $144 a year for 10,000 daily credits and premium endpoints is a different order of magnitude from the free plan.

One caveat before you buy Starter for real-time trading. The pricing page's own comparison table lists **stock quotes via API as 15-minute delayed on every paid plan**, Starter through Prime. Real-time stock quotes are listed for the Google Sheets add-on. Options behave differently: real-time options quotes and full OPRA chains start at Trader. So if your plan is to drive a live stock strategy through the REST API, confirm the exact freshness of the endpoint you need with support before committing to a year.

**Move to Trader at $30/month annual** if you need real-time options chains, or if your API usage runs into the thousands of calls a day. $360 a year for 100,000 daily credits and unlimited history is the tier where light production use becomes viable.

**Commercial is the only path for redistribution.** If your app, dashboard, or product shows the data to anyone else, the self-service licenses are internal-use only. Commercial adds the display license, WebSocket streaming, and tick-level data, and Market Data states plainly that you sign nothing with the exchanges and pay nothing more as your user base grows.

There is one eligibility gate that catches people out. Every self-service plan labels its real-time data **non-pros only**, with a link to the professional status explainer. If you are registered as a professional trader, you cannot buy real-time data on any of these plans, at any price. Check that before you plan around it.

👉 [Compare all six plans on the official pricing page](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## FAQ

**Does the free plan include real-time data?**
No. Free Forever gives 24-hour delayed stock quotes and 24-hour delayed option quotes and chains, plus one year of history. Market Data also publishes SmartMid, a real-time midpoint price derived from its own pricing model and available across plans, but a model midpoint is not an exchange real-time quote and cannot substitute for one when you need last-sale prices.

**Will I be charged when the trial ends?**
Not on the self-service plans. No card is taken to start, and at day 30 the account switches to Free Forever. You are billed only if you upgrade during the trial.

**Can I extend the trial past 30 days?**
The trial is fixed at 30 days with no renewal or extension. If you need more evaluation time, a monthly subscription with the two-week refund window is the documented workaround.

**Is there an unlimited request plan?**
No. Market Data states it does not sell unlimited plans because server capacity has to be provisioned. Anything above 100,000 requests per minute goes through a custom plan built around your use case.

**What is the refund policy?**
Two weeks from purchase, full refund, on the self-service plans. Because the trial already covers nearly every feature, refunds in practice tend to involve dissatisfaction with real-time or current-day data. Support is docs-only on Free, Monday to Friday on Starter and Trader, and seven days a week on Quant and Prime.

## Before you click buy

Match the plan to the job rather than the other way round. Daily bars, a student project, or a spreadsheet: Free Forever costs nothing and covers it. Earnings data, five years of history, or a real need for more than 100 credits a day: annual Starter at $12/month. Real-time options or production-level API volume: annual Trader at $30/month. Showing the data to your own users: Commercial, and nothing else will do.

Two things to confirm first. Check whether you qualify as a non-professional, since that determines whether real-time data is available to you at all. And check whether you can commit to an annual term, because the 60% discount requires it; if you cannot, start monthly and upgrade later, with unused time credited when you move up.

👉 [Start free, or take the 30-day trial and decide with real data](https://www.marketdata.app/marketdata/aff/go/frvpsa)
