# ScraperAPI Cost Explained: How Much Does It Actually Cost Per Request, Which Plan Is Right for You, and Is It Worth the Price? (Full Plan Breakdown + Hidden Credit Traps Revealed)

You Googled "scraperapi cost" because you want a real answer, not the kind of vague hand-waving that pricing pages are famous for. Fair. The thing is, ScraperAPI's pricing is genuinely simple on the surface — a handful of plans, a handful of dollar amounts — and then spectacularly confusing the moment you try to figure out what you're *actually* getting for that money.

The short version: **what you pay isn't what you think you're paying**, because the price on the plans page is measured in "credits," and credits don't have a fixed relationship with requests. One request to a regular blog costs 1 credit. One request to Amazon costs 5. One Google search result costs 25. LinkedIn? 30. Throw in JavaScript rendering on top and that number climbs again, and if you combine features, the math becomes deliberately non-linear.

This is the article that explains all of that before you hand over a credit card. Let's go through it properly.

---

**What Is ScraperAPI and Who Is It For?**

ScraperAPI is a web scraping API built to handle the tedious infrastructure work that sits between you and the data you need: proxy rotation across 40 million+ IPs in 50+ countries, CAPTCHA solving, JavaScript rendering through headless browsers, automatic retries, and anti-bot bypass for systems like Cloudflare, Datadome, and PerimeterX. You make one API call, you get clean HTML or parsed JSON back. The whole stack in between is ScraperAPI's problem.

It was founded in 2018 and now serves over 10,000 companies — including names like Deloitte, Sony, and Alibaba — processing around 36 billion API requests a month. Its primary audience is developer teams building automated data pipelines: price monitoring for e-commerce, SERP tracking for SEO, lead gen scraping, market research, and AI training data collection.

If you write code and you need data at scale, this is built for you. If you don't write code, ScraperAPI is probably the wrong tool (more on that near the end).

👉 [Start a free trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

**The Credit System: The Part That Bites Everyone**

Every ScraperAPI plan gives you a monthly pool of API credits. Every request you make drains some number of those credits. But — and this is where people get blindsided — the drain isn't uniform.

Here's the base cost by domain type:

| Domain Type | Base Credits per Request | Examples |
| --- | --- | --- |
| Normal (standard HTML) | 1 | Blogs, news sites, basic pages |
| E-Commerce | 5 | Amazon, eBay, Walmart |
| SERP | 25 | Google, Bing (all subdomains) |
| Social Media | 30 | LinkedIn |

And that's before you add any parameters. Feature flags stack on top:

| Parameter | Extra Credits Added |
| --- | --- |
| `render=true` (JavaScript rendering) | +10 |
| `screenshot=true` | +10 |
| `premium=true` (premium proxies) | +10 |
| `ultra_premium=true` | +30 |
| `premium=true` + `render=true` combined | +25 total (not +20) |
| `ultra_premium=true` + `render=true` combined | +75 total (not +40) |
| Cloudflare / Datadome / PerimeterX bypass (auto) | +10 each |

That last column is important. Combining `premium=true` and `render=true` costs 25 extra credits — *not* the 20 you'd expect from adding them individually. Combine `ultra_premium` and rendering and you're looking at 75 credits per request, nearly double the naive sum. This non-linear stacking is documented but not prominently communicated, and it's the primary reason users watch their credit balance vanish faster than expected.

Parameters that cost *nothing* extra: `country_code`, `session_number`, `wait_for_selector`, `device_type`, `output_format`, `keep_headers`, `autoparse`. These are free to use regardless of plan.

One important fairness note: **ScraperAPI only charges for successful requests** — specifically, responses with 200 and 404 status codes. Failed scrapes (5xx errors, timeouts that aren't your fault) don't consume credits. That's a genuinely user-friendly policy worth acknowledging.

---

**ScraperAPI Cost: Full Plan Comparison Table**

Here are all current plans with monthly and annual pricing. Annual billing gets you a flat 10% discount across every tier.

| Plan | Monthly Price | Annual Price (per mo) | Credits/Month | Concurrent Threads | Geotargeting | PAYG Available | Get Started |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | 1,000 (+5,000 trial, 7 days) | 5 | None | No | [Start Free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only | No | [Get Hobby](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only | No | [Get Startup](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global (50+ countries) | No | [Get Business](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** ⭐ Most Popular | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | Yes | [Get Scaling](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global | Yes | [Get Professional](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global | Yes | [Get Advanced](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global | Yes | [Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

A few things that don't jump out from the table alone:

- **Geotargeting is hard-gated by tier.** Hobby and Startup only give you US and EU proxies. If your project requires targeting users in Southeast Asia, Latin America, or anywhere outside the US/EU, you need Business ($299/mo) or above.
- **Pay-As-You-Go only unlocks at Scaling and above.** On Hobby, Startup, and Business, running out of credits mid-cycle means you're done until the next billing date — unless you upgrade.
- **Credits don't roll over.** Unused credits reset at renewal. Don't buy more than you'll actually use in a month.
- **Analytics history is capped at 30 days on Hobby/Startup** — Business and above get unlimited history in the dashboard.

---

**What Does ScraperAPI Actually Cost Per 1,000 Requests?**

This is the number that actually matters, and it varies enormously by use case. Here's how the effective cost breaks down across plans when you factor in multipliers:

| Plan | Standard Pages | Amazon (5x) | Google SERP (25x) | JS Rendering (10x) | Ultra-Premium + JS (75x) |
| --- | --- | --- | --- | --- | --- |
| Hobby ($49) | $0.49/1K | $2.45/1K | $12.25/1K | $4.90/1K | $36.75/1K |
| Startup ($149) | $0.15/1K | $0.75/1K | $3.73/1K | $1.49/1K | $11.18/1K |
| Business ($299) | $0.10/1K | $0.50/1K | $2.49/1K | $1.00/1K | $7.48/1K |
| Scaling ($475) | $0.095/1K | $0.48/1K | $2.38/1K | $0.95/1K | $7.13/1K |

Read that Amazon + ultra-premium + JS rendering row on the Hobby plan: **$36.75 per 1,000 requests**. For a plan that costs $49/month and is marketed as "100,000 credits," you can exhaust the entire balance with roughly 1,333 requests if you're hitting protected e-commerce pages with all features enabled. That's the gap between the headline number and reality that trips people up most.

---

**Is There a Free Plan? Is There a Trial?**

Yes to both. New accounts get **1,000 free API credits per month** with up to 5 concurrent connections, no credit card required. On top of that, the first 7 days bump you up to **5,000 credits** for testing purposes.

The trial is actually worth using properly. Don't test it on a dummy URL — test it on your *real* scraping targets. If you're planning to scrape Amazon, use those 5,000 credits on actual Amazon product pages. Watch the credit consumption. If a 100-page test burns 500 credits, you'll know your plan math before you commit to anything paid.

👉 [Start your free trial — no card needed](https://www.scraperapi.com/?fp_ref=coupons)

---

**Hobby vs. Startup vs. Business vs. Scaling: Which Plan Should You Pick?**

This is the question that matters more than the raw dollar amount. Here's the honest breakdown by use case:

**Hobby ($49/mo) makes sense if** you're a developer running a side project or a prototype — monitoring a few dozen product pages, tracking some keywords, testing an idea. 100,000 credits covers a lot of ground for simple, unprotected HTML pages. It falls apart fast once Amazon or Google enters the picture, so know your targets before committing.

**Startup ($149/mo) makes sense if** you've got consistent volume — a small SaaS product, an agency running scraping jobs for clients, or a pipeline that runs daily. 1 million credits with 50 concurrent threads is a meaningful step up, though you're still capped at US/EU proxies. If you need global geotargeting, this tier won't get you there.

**Business ($299/mo) makes sense if** you need global geotargeting (not just US/EU), you're running production infrastructure that other parts of your business depend on, or you need unlimited analytics history in the dashboard. The 100-thread concurrency also starts to matter for larger parallel workloads at this tier.

**Scaling and above** is for when you've moved past the "which plan" question and into production-scale operations. Scaling unlocks Pay-As-You-Go overflow billing, so you're never hard-cut-off mid-month — credits just continue at a fixed rate instead of stopping. Professional and Advanced include PAYG by default as well, and the per-credit cost drops meaningfully at each tier.

**Enterprise** is for teams whose monthly volume exceeds what the Advanced plan provides (22M+ credits) or who need custom SLAs, dedicated infrastructure, or negotiated pricing. 👉 [Contact the sales team](https://www.scraperapi.com/?fp_ref=coupons) for a quote.

---

**Credit Multipliers: Real-World Scenarios to Sanity-Check Your Budget**

Let's run through three common use cases with actual math so you can see how the numbers behave in practice.

**Scenario 1: Scraping 10,000 Amazon product pages per month, no rendering**
- Amazon base cost: 5 credits/request
- 10,000 × 5 = 50,000 credits
- Fits within the Hobby plan (100,000 credits). Monthly cost: $49.

**Scenario 2: Scraping 5,000 Google SERP results per month, no rendering**
- Google base cost: 25 credits/request
- 5,000 × 25 = 125,000 credits
- Exceeds Hobby (100,000 credits). Need Startup ($149/mo, 1M credits). Monthly cost: $149.

**Scenario 3: Scraping 20,000 Cloudflare-protected e-commerce pages with JS rendering**
- Base domain cost: 1 (standard domain)
- Cloudflare bypass: +10
- JS rendering: +10
- Total: 21 credits/request
- 20,000 × 21 = 420,000 credits
- Exceeds Hobby. Need Startup (1M credits). Monthly cost: $149.

The pattern you'll notice: the moment you leave plain HTML pages behind, the math shifts substantially. Run your own numbers with ScraperAPI's [Domain Multiplier tool](https://www.scraperapi.com/?fp_ref=coupons) in the dashboard before committing to a plan.

---

**Where ScraperAPI Performs Well — and Where It Doesn't**

Performance varies significantly by target site. Independent benchmarking (Scrapeway, April 2026) found ScraperAPI's success rates to be highly site-dependent:

- **Zillow: 100%** success rate — ScraperAPI's structured data endpoint is excellent here
- **Amazon: ~98%** — one of its strongest use cases; parsed JSON with 18+ fields per product
- **Etsy: ~99%**, Walmart: ~93%, LinkedIn: ~95%
- **Realtor.com: ~12%** — poor
- **Instagram, Twitter/X, Booking.com: 0%** — complete failure in independent tests

Overall average success rate sits around 62–63%, slightly above the industry average of ~58–59%. Average response time of 5–7 seconds is better than the industry average of ~9.8 seconds.

The structured data endpoints — which return parsed JSON instead of raw HTML — are available for Amazon (product, search, offers), Google (SERP, Shopping, Maps, News, Jobs), Walmart (product, search, category, reviews), eBay, and Redfin. For these platforms specifically, ScraperAPI saves significant development time compared to building custom parsers.

**What it can't do:** ScraperAPI explicitly forbids scraping data behind login walls. It supports session persistence (same IP across multiple requests), but it can't fill forms, handle two-factor authentication, or navigate protected areas that require being logged in. If your target requires authentication, you'll need a different tool.

---

**What Real Users Say**

Aggregating across G2 (4.4/5, 16 reviews), Capterra (4.6/5, 62 reviews), and Trustpilot (4.5/5, 43 reviews), the feedback is fairly consistent. Capterra's sub-ratings: Ease of Use **4.9/5**, Customer Service **4.6/5**, Features **4.5/5**, Value for Money **4.5/5**.

The recurring praise: clean documentation, genuinely quick setup (existing scraper code can often be updated to route through ScraperAPI with minimal changes), and responsive support. Multiple reviewers specifically called out that upgrading or downgrading plans was painless.

The recurring complaints: the credit multiplier math surprises people who didn't read the fine print before signing up, performance variability on harder targets, and the fact that credits don't roll over — if you have a quiet month, you lose those credits.

> "Breakdown of credit costs can be confusing." — Verified Capterra reviewer, Founder

> "Works great for Amazon and Google, solid for the standard e-commerce use case." — Multiple G2 reviewers

---

**Things Worth Knowing Before You Sign Up**

A few gotchas that aren't obvious from the pricing page:

- **404 responses consume credits.** Both 200 and 404 status codes are charged. Only true errors (5xx) are free.
- **Cancelled requests are charged** if you cancel before the 70-second processing window completes.
- **10-minute forced caching on difficult targets.** If you need time-sensitive data (live prices, stock levels) from hard-to-scrape sites, you may get results that are up to 10 minutes old.
- **DataPipeline has a separate, higher credit schedule.** ScraperAPI's no-code data pipeline feature charges up to 6 credits per request for what would cost 1 credit via the standard API. If you use DataPipeline for basic scraping, your effective credit burn is 6x higher.
- **No proactive usage alerts.** There's no email or SMS notification when you're approaching your credit limit. You have to check the dashboard manually.
- **Annual plans don't get PAYG overflow** — only monthly Scaling, Professional, Advanced, and Enterprise plans include PAYG.

---

**Annual Billing: Is the 10% Discount Worth It?**

Annual billing gives you a flat 10% off every plan tier — automatically, no code needed. On the Hobby plan, that's $49 → $44.10/month (saving $58.80 over a year). On Scaling, it's $475 → $427.50/month (saving $564/year).

Whether it's worth it depends on how confident you are about your volume staying consistent. If you're still testing, stay monthly — you can downgrade or cancel freely. Once your scraping operation has been stable for 2–3 months and you know which plan you'll be on long-term, the annual discount is a straightforward win.

👉 [Compare annual vs. monthly pricing and choose your plan](https://www.scraperapi.com/?fp_ref=coupons)

---

**Is ScraperAPI Worth It?**

For developer teams scraping well-supported targets — Amazon, Google, Zillow, Walmart, Etsy — ScraperAPI is a solid, well-documented, and widely-used choice. The proxy pool is large, the structured data endpoints are genuinely useful, and the pricing at the Startup/Business tier is competitive with alternatives like ScrapingBee and Scrapfly for most common workloads.

It's a worse choice if your targets are social media platforms, travel sites, or anything requiring authentication — the success rates on those are either zero or require workarounds ScraperAPI doesn't support.

And if you're not a developer — if you're in sales ops, marketing, or research and you need data from a website without writing any code — ScraperAPI is simply the wrong tool. It requires code to integrate, JSON parsing to use the output, and a developer mindset to size and manage correctly.

For everyone who *is* the target audience: the free trial is legitimately useful. Five thousand credits, no credit card, point it at your real targets and watch the dashboard. That's the best way to know whether the Hobby plan covers your use case or whether you'll need to step up before the first invoice arrives.

👉 [Start your free ScraperAPI trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

**Frequently Asked Questions**

**Does 1 API request always cost 1 credit?**
No. The base cost depends on the target domain: standard pages cost 1 credit, Amazon costs 5, Google costs 25, LinkedIn costs 30. Parameters like JavaScript rendering (+10), premium proxies (+10), and ultra-premium (+30) add on top — and combining them costs more than the sum.

**What happens when I run out of credits mid-month?**
On Hobby, Startup, and Business: you stop getting data until the next billing cycle unless you upgrade. On Scaling, Professional, Advanced, and Enterprise: Pay-As-You-Go kicks in at a fixed rate, so you keep going and pay for extra usage separately.

**Can I cancel anytime?**
Yes. Cancellation is available from the dashboard at any time with no cancellation fee. You won't be charged again after cancelling.

**Is there a refund policy?**
Yes — 7-day no-questions-asked refund. If the service doesn't meet your needs in the first week, contact support.

**Do unused credits roll over?**
No. Credits reset at each renewal date. Size your plan to your actual monthly usage rather than buying extra "just in case."

**Is the 10% annual discount applied automatically?**
Yes. Switch to annual billing at checkout and the discount is applied without needing a code.

**Can ScraperAPI scrape sites that require login?**
No. ScraperAPI's terms explicitly prohibit scraping behind login walls. For login-required sites, you need a browser-based tool that operates within an active session.
