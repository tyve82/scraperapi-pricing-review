# Web Scraping API Services: The Real Story Behind ScraperAPI's Plans, Pricing, and Whether It's Actually Worth It — Plus How It Stacks Up Against the Competition (With a Complete Plan Breakdown and Free Trial Guide)

If you've spent any time looking into web scraping api services, you've probably run into a handful of names that keep popping up. ScraperAPI is almost always one of them. It gets recommended on Reddit, it shows up in developer blogs, and it has a free tier — which is basically all you need to become the default recommendation on a Stack Overflow thread.

But "it keeps getting recommended" isn't the same as "it's right for your specific project." So let's actually dig in.

---

**What Is ScraperAPI and What Problem Does It Solve?**

Before we get into plans and pricing, it's worth being clear about what kind of tool ScraperAPI actually is, because there's a decent amount of confusion out there.

ScraperAPI is not a no-code scraping tool. It doesn't have a point-and-click interface where you select columns and export to Google Sheets. What it is, is a proxy rendering endpoint — a piece of infrastructure that sits between your code and the web. You send it a URL, it routes that request through a rotating pool of 40+ million IPs, optionally runs headless Chrome to handle JavaScript, solves CAPTCHAs when it encounters them, and returns the HTML (or structured JSON, depending on which endpoint you use).

The core value proposition is simple: it takes care of the stuff that makes scraping at scale genuinely painful — IP bans, bot detection, browser fingerprinting, rate limiting — so you can focus on the data you actually want.

The company was founded in 2018, is headquartered in Las Vegas, and processes roughly 36 billion API requests a month for over 10,000 companies, including names like Deloitte, Sony, and Alibaba.

That's the pitch. The pricing is where things get more interesting — and more complicated.

---

**The Credit System: What You're Actually Paying For**

Every ScraperAPI plan comes with a bucket of API credits. The default assumption most people make — understandably — is that one API request burns one credit. That's technically true for the simplest possible case: a basic, unprotected HTML page with no special parameters.

In reality, the credit cost per request depends heavily on two things: the domain you're targeting, and the feature flags you pass with each call.

Here's how domain-based pricing works:

- A normal blog or news site: **1 credit per request**
- Amazon, eBay, or Walmart product pages: **5 credits per request**
- Google, Bing, or other search engines: **25 credits per request**
- LinkedIn: **30 credits per request**

On top of that, optional parameters add their own multipliers:

| Parameter | Extra Credits |
| --- | --- |
| `render=true` (JavaScript rendering) | +10 |
| `premium=true` (premium proxy) | +10 |
| `screenshot=true` | +10 |
| `ultra_premium=true` | +30 |
| `premium=true` + `render=true` combined | +25 total (not +20) |
| `ultra_premium=true` + `render=true` combined | +75 total (not +40) |

That last detail is the one that catches people off guard: combining premium proxy with JavaScript rendering costs more than the sum of the parts. It's documented, but you have to dig for it.

One fair detail worth mentioning: **ScraperAPI only charges for successful requests**. If a scrape fails outright (anything other than a 200 or 404 response), the credits aren't burned. You're paying for data that was actually delivered, not for the service's own failures. 404s do count, but genuinely failed attempts don't.

The practical implication of all this: when you see "100,000 credits" on the Hobby plan, the real number of pages you can scrape ranges from 100,000 (simple HTML, no frills) down to roughly 1,333 (ultra-premium proxy + JavaScript rendering on a protected site). That's a 75x spread. Knowing your actual use case before choosing a plan isn't optional — it's the whole game.

---

**ScraperAPI Plans: Full Comparison**

Here's the complete current lineup. All paid plans include JS rendering capability, premium proxies, JSON auto-parsing, rotating proxy pools, custom headers, CAPTCHA and anti-bot bypass, custom sessions, automatic retries, unlimited bandwidth, and a 99.9% uptime guarantee. The differences between tiers are volume, concurrency, geotargeting scope, and whether you get Pay-As-You-Go overflow billing.

| Plan | Monthly Price | Annual Price (per mo) | API Credits/Month | Concurrent Threads | Geotargeting | Get Started |
| --- | --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | 1,000 (+ 5,000 trial for 7 days) | 5 | None | [ Start for Free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only | [ Get the Hobby Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only | [ Get the Startup Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global (50+ countries) | [ Get the Business Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** *(Most Popular)* | $475/mo | $427.50/mo | 5,000,000 | 200 | Global | [ Get the Scaling Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global | [ Get the Professional Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global | [ Get the Advanced Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom quote | Custom | 22,000,000+ | 500+ | Global | [ Contact Sales for Enterprise](https://www.scraperapi.com/?fp_ref=coupons) |

A few things the table doesn't make obvious:

**Geotargeting is locked behind the Business tier.** The Hobby and Startup plans are restricted to US and EU proxies only. If your project requires country-level targeting outside North America and Europe — say, you're monitoring prices in Southeast Asia or tracking SERP results for Japanese keywords — you need at minimum the Business plan at $299/month.

**Pay-As-You-Go is only available from Scaling upward.** On Hobby, Startup, and Business, running out of credits mid-cycle means you're cut off. Your only option is upgrading to the next tier or contacting support. If you're running anything time-sensitive or production-critical, this is worth knowing before you commit to a lower-tier plan.

**Credits don't roll over.** Whatever unused credits remain at the end of your billing cycle reset to zero. There's no accumulation. Size your plan to your actual monthly volume.

**Annual billing gives you 10% off** — no code needed, it's applied automatically at checkout.

---

**Is There a Free Trial or Discount?**

Yes, and it's actually useful. New accounts get 1,000 free API credits per month just for signing up — no credit card required. For the first 7 days, that bumps up to 5,000 trial credits, which is enough to run your actual scraping targets against the service before committing to anything.

The reason this matters more than it sounds: a 5,000-credit trial on simple HTML pages is 5,000 test requests. The same trial against Amazon with JavaScript rendering enabled is roughly 333 requests. Running your own numbers during the trial is the only reliable way to figure out which plan actually fits your volume.

There's also a **7-day, no-questions-asked refund policy** on paid plans. If you sign up and the service doesn't work for your use case, you can get a full refund without explaining yourself.

For new users on monthly billing, the promo code **START10** gives 10% off your first month. Annual billing automatically applies the 10% discount without needing a code.

[👉 Start your free trial — no credit card required](https://www.scraperapi.com/?fp_ref=coupons)

---

**Which Plan Should You Actually Pick?**

This is the question that matters more than the raw price comparison, and the right answer depends almost entirely on what you're scraping.

**Pick the Free plan** if you're just testing the service or running a very lightweight personal project. The 1,000 monthly credits and 5 concurrent connections are genuinely useful for learning the API before spending anything.

**Pick the Hobby plan ($49/mo)** if you're running a side project, a prototype, or monitoring a handful of product pages. 100,000 credits against plain HTML pages goes a long way. Just be honest with yourself about whether your actual targets — once you account for multipliers — fit inside that budget.

**Pick the Startup plan ($149/mo)** if you've graduated from casual scraping and need consistent volume for a small SaaS product or agency workflow. One million credits with 50 concurrent threads is a meaningful step up, though you're still limited to US/EU geotargeting.

**Pick the Business plan ($299/mo)** if global geotargeting is a requirement, or if you're running production infrastructure that other parts of your business depend on. This is also where unlimited analytics history kicks in — Hobby and Startup are capped at 30 days of dashboard history, which can be limiting when you need to audit usage or debug patterns.

**Pick Scaling and above ($475+/mo)** if you're past the "which plan" question and into "how do we make this predictable at high volume." These tiers add Pay-As-You-Go overflow billing, so you're never hard-capped mid-cycle. Priority support starts at the Professional tier.

---

**What ScraperAPI Is Actually Good At (And Where It Falls Short)**

Independent benchmarking from third-party testers in 2026 shows a clear pattern: ScraperAPI performs strongly on a specific set of targets and struggles on others.

On the strong side: Amazon, Walmart, Etsy, Zillow, and Google all show 90%+ success rates in independent testing. The structured data endpoints for Amazon in particular are frequently cited as one of the service's best features — you get parsed JSON with 18+ fields (price, reviews, BSR, variants, seller info, images) without having to build your own parser. There are 18 structured data endpoints total across Amazon, Google, Walmart, eBay, and Redfin.

On the struggling side: Instagram, Twitter/X, and Booking.com all showed 0% success rates in independent benchmarks. Social media scraping is essentially off the table. LinkedIn works at roughly 95% success, but at 30 credits per request, the economics get uncomfortable fast for anything at scale.

Sites requiring login are also explicitly outside what ScraperAPI supports. The service allows session persistence via a `session_number` parameter (keeping the same IP across multiple requests), but it doesn't handle form filling, two-factor authentication, or scraping data that lives behind a login wall. That's not a limitation unique to ScraperAPI — it's a common one across web scraping API services — but it's worth knowing upfront.

One quirk that surprised some users: a 10-minute forced caching period applies to certain difficult targets. If you're scraping time-sensitive data like live pricing or inventory levels, you may receive results up to 10 minutes stale. This is documented, but not prominently.

---

**How ScraperAPI Compares to Other Web Scraping API Services**

The web scraping API market in 2026 has a handful of well-established players, each with a different positioning:

**Bright Data** is the enterprise standard. It operates 150+ million IPs across 195 countries, charges a flat $1.50 per 1,000 requests (regardless of rendering or proxy type), and achieved 98.87% average success rate in independent testing. The flat pricing means no multiplier math — you pay the same whether JavaScript rendering is needed or not. The trade-off is that you're paying the premium rate even on basic pages where competitors charge $0.10.

**Scrape.do** is the most interesting competitor on value-per-dollar. It achieved 98.61% average success rate (the best in recent independent benchmarks) at $0.60 average cost per 1,000 requests. Plans start at $29/month. For teams where budget matters as much as reliability, it's worth testing.

**ScrapingBee** starts at the same $49/month as ScraperAPI's Hobby plan and scored 96.62% average success rate in independent testing. One key difference: JavaScript rendering is enabled by default at 5 credits per request. If you forget to explicitly disable it for simple pages, you'll burn through credits 5x faster than intended.

**Scrapfly** starts at $30/month and achieved 93.86% average success in testing. It's notable for having open-source scrapers for 40+ domains on GitHub and offering an AI-powered extraction API.

**Oxylabs** is the other enterprise-tier option, operating 177+ million IPs. It charges by bandwidth (GB) rather than requests, which makes cost prediction harder but eliminates per-feature multipliers.

Where ScraperAPI generally lands in this landscape: it's a solid middle-ground choice for developer teams that have working scraper code and primarily need a reliable proxy layer. It's straightforward to integrate, well-documented, and performs consistently on mainstream e-commerce and SERP targets. It's not the cheapest option and it's not the highest-performing option, but it hits a reasonable balance of the two.

---

**What Real Users Say**

ScraperAPI sits at roughly 4.5/5 on Trustpilot, 4.4/5 on G2, and 4.6/5 on Capterra across a combined 120+ reviews. The Capterra sub-ratings tell a fairly specific story: Ease of Use scores 4.9/5 — higher than any other category — which aligns with the most common positive feedback: the integration is genuinely simple, documentation is clean, and you can be up and running in minutes if you have existing scraper code.

The negative feedback clusters in two areas: pricing surprises (specifically, users encountering multipliers they didn't fully account for when they first signed up) and reliability inconsistencies on harder, less common targets. Neither complaint is rare in the web scraping API space — credit multiplier complexity and site-specific reliability variance are basically industry-wide challenges — but they come up often enough with ScraperAPI to be worth mentioning.

One user review flagged something worth highlighting: the 30-day analytics history cap on lower-tier plans. If you're running a project where you need to look back further than a month to debug patterns or audit usage, the Business plan's unlimited analytics history is less of a premium feature and more of a practical necessity.

---

**The DataPipeline Feature: Automation Without Code**

Beyond the core scraping API, ScraperAPI offers a DataPipeline product — a no-code interface that lets you set up scheduled scraping jobs with webhook delivery, without writing any code. It's aimed at people who need recurring data collection but don't want to manage a cron job or scheduling infrastructure.

One thing worth knowing before you start using it: DataPipeline has a separate, higher credit schedule than the standard API. A basic normal-page request costs 6 credits in DataPipeline versus 1 credit via the standard API. For SERP requests, it's 30 credits versus 25. The premium-heavy combinations are closer in price, but the base rate gap is significant. If you're planning to run DataPipeline jobs at scale, factor in the 6x multiplier on basic requests before estimating monthly credit consumption.

---

**A Few Practical Tips Before You Sign Up**

If you're seriously evaluating ScraperAPI for a project, here's what will save you the most time and money:

**Run your actual targets during the free trial.** The 5,000 trial credits are specifically designed for this. Don't test on a simple blog and then extrapolate — test on Amazon, or Google, or whatever your real targets are. Watch the dashboard. See how fast credits burn. Do the math for monthly volume before you commit to a plan.

**Use the dashboard's Domain Cost Estimator.** It's in the account section and lets you check the credit cost for a specific URL before you run a large batch. This is the fastest way to avoid the "I thought I had 100,000 requests" surprise.

**Don't enable premium features unless the target requires them.** Domain-based pricing is automatic — Amazon always costs 5 credits, Google always costs 25. But `render=true`, `premium=true`, and `ultra_premium=true` are optional parameters you control. Don't add them reflexively; add them only when a target actually blocks you without them.

**For Amazon and Google, use the Structured Data Endpoints.** If you're scraping those specific platforms, the SDEs return clean JSON with comprehensive field coverage and save you from building and maintaining your own parsing logic. They cost more credits per request, but the developer time saved is usually worth it for anything beyond a prototype.

---

**Bottom Line**

ScraperAPI is a solid, focused tool for a specific job: adding a reliable proxy and anti-bot layer to scraper code you're already running. If that's your situation — you have working code, you're targeting mainstream sites like Amazon, Google, Walmart, or Zillow, and you want a drop-in solution that handles the infrastructure headaches — it's a reasonable choice that's been proven at serious scale.

The main thing to be clear-eyed about going in is the credit system. The headline credit numbers and the actual pages you can scrape are two very different things once multipliers enter the picture. Run your numbers on your specific targets before picking a plan, use the free trial to verify, and you'll avoid most of the negative experiences that show up in user reviews.

[👉 Start your free 7-day trial — 5,000 credits, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)
