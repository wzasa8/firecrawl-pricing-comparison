# Cheapest web crawler for AI: what $0.60 to $3.80 per 1,000 pages buys, which free tiers cover your volume, and the credit rules that quietly multiply the bill (all Firecrawl plans compared)

Self-hosted Crawl4AI costs nothing per page beyond the servers and proxies you run it on. Crawl4AI's hosted cloud lands around $0.10 per 1,000 pages, Spider advertises from $0.16, and Firecrawl spans $3.80 per 1,000 pages on Hobby billed monthly down to $0.60 on Scale billed annually.

Firecrawl is not the cheapest crawler for AI pipelines, and the rest of this article doesn't pretend it is. What it does is show where each per-page number comes from, which credits get multiplied by a JSON output format or a 404 response, what the annual discount is worth in dollars, and the page volumes where paying Firecrawl's rate is the sensible call.

> **Under 1,000 pages a month:** the Firecrawl free tier covers it at $0 (1,000 credits monthly, 2 concurrent browsers).
> **1,000 to 5,000 pages, hosted:** Hobby at $16/month billed annually or $19 month-to-month. The yearly commitment saves $36.
> **100,000+ pages with an ops team:** price Crawl4AI self-hosted or Spider against your actual page weight before you commit to any subscription.

👉 [Start on the Firecrawl free tier and test your own URLs](https://firecrawl.link/frvps)

## Every Firecrawl plan, with the per-page math done

Firecrawl bills in credits, and one credit buys one page on a basic scrape or crawl. Prices below are from the current pricing page, shown as monthly billing first and the monthly equivalent of annual billing second.

| Plan | Price (monthly / annual) | Credits per month | Cost per 1,000 pages (monthly / annual) | Sign up |
| --- | --- | --- | --- | --- |
| Free | $0 / $0 | 1,000 | $0 | [Use the free plan](https://firecrawl.link/frvps) |
| Hobby | $19 / $16 | 5,000 | $3.80 / $3.20 | [Open a Hobby account](https://firecrawl.link/frvps) |
| Standard | $99 / $83 | 100,000 | $0.99 / $0.83 | [Choose Standard](https://firecrawl.link/frvps) |
| Growth | $399 / $333 | 500,000 | $0.80 / $0.67 | [Compare Growth pricing](https://firecrawl.link/frvps) |
| Scale | $749 / $599 | 1,000,000 | $0.75 / $0.60 | [See the Scale plan](https://firecrawl.link/frvps) |
| Enterprise | Custom | Custom | Custom | [Ask about Enterprise terms](https://firecrawl.link/frvps) |

Two things in that table decide more purchases than the price column does.

Credits don't roll over on Free, Hobby, Standard or Growth. Whatever is left when the cycle resets disappears. Scale carries unused credits for one month, and Enterprise negotiates its own terms. If your volume swings between 20,000 and 90,000 pages a month, the 70,000 credits you didn't use in the quiet month are worth nothing the following month.

Concurrency caps how fast a big crawl finishes rather than what it costs. The free plan runs 2 concurrent browsers; the Standard plan lists 25 concurrent requests. Firecrawl also adds an overage allowance when pay-as-you-go is switched on (1,500 credits on Hobby, 30,000 on Standard, 150,000 on Growth, 600,000 on Scale) so a burst doesn't cut off mid-crawl. The allowance is headroom, not credits you keep, and requests return HTTP 402 once it's spent.

## The per-page price is a floor, not your bill

A credit is not always one page, and this is where low headline rates stop matching the invoice.

- A page that responds with 403 or 404 gets returned to you and still costs 1 credit. Only a scrape that returns no result at all goes unbilled.
- JSON, Question and Highlight output formats add 4 credits per page, so a structured scrape costs 5.
- Parsing a PDF adds 1 credit per PDF page.
- Search costs 2 credits per 10 results, and scraping those results adds the per-page cost on top.
- Interact costs 2 credits per browser minute.

| What you're doing | Credits per page | Hobby monthly, per 1,000 pages | Standard monthly, per 1,000 pages |
| --- | --- | --- | --- |
| Basic Markdown or HTML scrape | 1 | $3.80 | $0.99 |
| Scrape with JSON or Question format | 5 | $19.00 | $4.95 |

Run a RAG pipeline that needs schema output on every page and Standard's real rate is $4.95 per 1,000 pages, not $0.99. Hobby goes to $19.00. That's the number to put next to Crawl4AI Cloud or Spider when your workflow can't live with plain Markdown.

Topping up costs more than the plan rate too. Extra credits sell at $5 per 1,000 on Hobby, per 2,000 on Standard, per 2,500 on Growth and per 5,000 on Scale, which works out to $5.00, $2.50, $2.00 and $1.00 per 1,000 pages. Every one of those sits above the subscription's own per-page cost, so size the plan to your peak month instead of leaning on overage.

👉 [Check the current Standard plan before you size your volume](https://firecrawl.link/frvps)

## What the annual discount is worth in dollars

"Save 16.7%" is easy to ignore. Here is the same discount in money.

| Plan | Monthly billing | Annual billing (per month) | Saved over 12 months |
| --- | --- | --- | --- |
| Hobby | $19 | $16 | $36 |
| Standard | $99 | $83 | $192 |
| Growth | $399 | $333 | $792 |
| Scale | $749 | $599 | $1,800 |

Hobby's $36 is the cheapest way to find out whether annual billing suits you at all. Month-to-month costs $3 more each month for the right to stop, which is worth paying while you're still testing whether a target site returns usable pages or walls you out. Once the crawl is stable and the volume is predictable, moving to annual takes 16.7% off, or 20% on Scale.

## Which free tier actually covers your volume

If you're crawling a few hundred pages a month, nothing here requires a card.

| Tool | Free allowance | Notes |
| --- | --- | --- |
| Firecrawl | 1,000 credits/month | Roughly 1,000 pages; 2 concurrent browsers; every endpoint available at paid-plan credit rates |
| Crawl4AI Cloud | 1,000 credits/month | 10 requests per minute, 2 concurrent |
| Exa | $10 credit/month | About 10,000 pages at $1 per 1,000 |
| TinyFish | 1,000 URLs per day | Fetch only, no stated overage price |

Firecrawl's free plan caps throughput at 10 requests per minute on `/scrape`, `/map` and `/search` and 2 per minute on `/crawl`, `/agent` and `/interact`. Credit costs are identical to paid plans, so a prototype built on the free tier produces an accurate bill estimate rather than an optimistic one. Exa's $10 monthly credit stretches further on paper because its Contents endpoint returns cached text at $1 per 1,000 pages; new accounts have also been advertised with an additional one-off $20 credit, so check what applies when you sign up.

## The $0 option costs something

Crawl4AI's library is Apache-2.0 with an added attribution clause and genuinely free to run. You supply the browsers, the proxies (bought separately), the retry logic, the rate limiting, and the repair work when a target site changes its markup. There's no SLA and no support contract. For a solo developer with steady targets, that trade is fine. For a team that gets paged when a crawl breaks, the hours have a price the license doesn't show.

Firecrawl's core is AGPL-3.0, and its self-hosting guide is explicit that Fire-engine isn't included and must run as a separate service. The default stack ships without screenshots or page actions, and Agent, Browser, interact plus the specialised formats require Firecrawl Cloud. AGPL's network clause matters if you embed the crawler in a product you serve to other people; internal tooling generally isn't affected by it.

👉 [See what the hosted plans include that self-hosting leaves out](https://firecrawl.link/frvps)

## Where Firecrawl earns the price gap

JavaScript rendering, whole-site crawling from a seed URL, and an MCP server that plugs into an existing agent stack all come with the subscription rather than as integration work. One credit balance covers scrape, crawl, map, search, extract, batch scrape, interact and monitor, so a pipeline that both finds pages and reads them doesn't need two vendors and two invoices.

Its search endpoint is the weak part. A benchmark published by Exa, which sells a competing search API and therefore has a stake in the result, put Firecrawl's search first on 41.6% of people queries, 61.7% of company queries and 26.3% of 597 research-paper queries, against Exa's own 75.5%, 81.5% and 63.3%. Median latency was 1.4 seconds versus 472 milliseconds. Those figures measure finding pages, not extracting them, which is the job Firecrawl is built for. Teams that need semantic discovery often put a search API in front and let Firecrawl handle the fetch.

A separate 20-page test published by Vaaya found that all the APIs it tried read the six purely static pages correctly; differences appeared only on hard pages, where Exa read 18 of 20 and only Jina Reader returned Airbnb's search results in full. The practical reading: on easy pages, cheap and expensive crawlers perform alike, so spend your budget on the pages that actually break.

## The cheaper per-page options, in numbers

These are listed for comparison only.

**Crawl4AI** is free self-hosted and about $0.10 per 1,000 pages on its cloud, where Starter is $10/month for 10,000 credits and a plain page costs 0.1 credit. A real-browser page costs 0.5 credit and a hard site 2.

**Spider** bills $1 per GB transferred plus $0.0001 per compute minute, with credits at $1 per 10,000 and top-ups from $5. Spider's own pricing guide states from $0.16 per 1,000 pages; a third-party comparison table lists $0.02 to $0.10 in HTTP mode. The vendor's own runs put 100,000 pages at $16 on light static pages, $27 to $33 on documentation and articles, and $138 to $148 on store and reference pages, none of which needed rendering or a premium proxy. Unlimited plans start at $40/month.

**Exa** charges $1 per 1,000 pages on Contents, with search at $4 per 1,000 queries (Lite) or $7 (Auto), answers at $5 per 1,000 and deep research at $12 per 1,000.

**ScrapingBee** costs $0.25 per 1,000 pages without JavaScript and $1.27 with it, since rendering burns 5 credits a page. Hobby is $19/month for 75,000 credits and 25 concurrent requests.

**Scrapfly** charges 1 credit for a datacenter request, 6 for a JavaScript-rendered page and 30 with a residential proxy. 100,000 basic pages fit Discovery at $30; the same volume fully rendered needs Pro at $100. It still bills some error statuses, 404 included.

**Apify** estimates about $0.20 per 1,000 pages without a browser and $0.50 to $5 with one. Free usage is $5/month; Starter is $19/month.

**Bright Data**'s Web Unlocker bills $1.50 per 1,000 successful requests and is built for sites behind Cloudflare, DataDome or CAPTCHAs. Its plans start at $499/month.

**WebCrawlerAPI** charges $2 per 1,000 pages and doesn't bill pages it was blocked from fetching.

## How to pick

Match the plan to the job rather than to the lowest per-page figure.

Crawling under 1,000 pages a month: use the Firecrawl free tier and stop there. It costs nothing, every endpoint works, and the credit math you learn on it carries over to a paid plan unchanged.

Crawling 1,000 to 5,000 pages a month and unwilling to run browsers yourself: Hobby on annual billing, $16/month, $3.20 per 1,000 pages, $36 saved against monthly. Skip it if most of your pages need JSON output, because 5 credits a page turns that into $16 per 1,000 pages and a cheaper API starts to win.

Crawling 100,000 pages or more: work out two numbers before paying anyone. First, what share of your target URLs return 404 or get blocked, since Firecrawl charges for those and the cheap alternatives often don't. Second, whether every page needs rendering and structured output, because that multiplier, not the list price, decides whether you land at $0.83 or $4.95 per 1,000 pages. If the answer is "mostly static, mostly clean," self-hosted Crawl4AI or Spider's weight-based billing will undercut any subscription here. If the answer is "JavaScript everywhere, and nobody on the team wants to own a browser fleet," Firecrawl's Standard or Growth tier is priced for exactly that.

👉 [Compare Firecrawl's plans and start on the free tier](https://firecrawl.link/frvps)
