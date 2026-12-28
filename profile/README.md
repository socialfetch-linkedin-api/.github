If you just want to pull public LinkedIn profiles, company pages, jobs, and posts into JSON without applying to LinkedIn's partner program, Social Fetch is one of the more straightforward ways to do it. A profile lookup costs 5 credits, a company page fetched by URL costs 1 credit on the v1 route, and new accounts get 100 free credits with no card required.

It is not automatically the right buy. Credits burn faster on enrichment and search than most pricing pages make obvious, a lookup that finds nothing still bills you, and an independent audit flagged both uptime-metric inconsistencies and platform-terms risk that you, as the customer, are expected to carry.

Quick disclosure before any numbers: the links on this page are affiliate links. If you sign up or pay through them, I earn a commission at no extra cost to you. That only works long term if you buy the right pack and don't get surprised by your renewal, so the billing catches get the same attention here as the features.

[👉 Try Social Fetch with 100 free credits and no card](https://socialfetch.dev/r/cash20)

Two things to know about that free balance before you plan a test. You don't need a credit card to receive the 100 credits. Before your first purchase, though, Social Fetch limits standard profile lookups on free credits to 5 lookups (25 credits at 5 credits each); the rest of your free balance works on other endpoints. And a completed lookup that returns nothing still spends credits, with one exception covered below.

## Social Fetch pricing and plans: every current tier compared

Prices below come from Social Fetch’s published pricing information checked in December 2026. Subscription credits and pay-as-you-go credits behave differently, so compare the monthly allowance, not just the headline price.

| Plan and billing cycle | Price | Credits included | Effective cost | Key difference | Get it |
| --- | ---: | ---: | ---: | --- | --- |
| Starter, monthly | $29/month | 18,000 credits | About $1.61 per 1,000 credits | Lowest monthly subscription; credits follow the plan’s billing terms | [ Choose Starter for lightweight ongoing jobs](https://socialfetch.dev/r/cash20) |
| Starter, yearly | $310/year | 18,000 credits per billing allowance | Equivalent to about $25.83/month | Same Starter allowance, billed annually instead of monthly | [ Get annual Starter and commit less per month](https://socialfetch.dev/r/cash20) |
| Growth, monthly | $79/month | 50,000 credits | About $1.58 per 1,000 credits | Middle monthly tier for regular enrichment or search | [ Choose Growth for recurring lead or job pulls](https://socialfetch.dev/r/cash20) |
| Growth, yearly | $850/year | 50,000 credits | Equivalent to about $70.83/month | Annual billing lowers the effective monthly price | [ Get annual Growth for a steady data pipeline](https://socialfetch.dev/r/cash20) |
| Scale, monthly | $225/month | 150,000 credits | About $1.50 per 1,000 credits | Lowest published subscription cost per credit | [ Choose Scale for higher-volume workloads](https://socialfetch.dev/r/cash20) |
| Scale, yearly | $2,430/year | 150,000 credits | Equivalent to about $202.50/month | Largest listed self-serve monthly allowance on annual billing | [ Get annual Scale for a committed production workload](https://socialfetch.dev/r/cash20) |
| Pro | From $999/month | Published entry price; exact allowance depends on configuration | Quote-dependent | For needs beyond the listed self-serve tiers | [ Check Pro options for a larger deployment](https://socialfetch.dev/r/cash20) |
| Pay as you go | Packs start at $14 | Published pack examples run from 1,000 credits at $14 to 230,000 at $379 | About $1.64–$1.65 per 1,000 credits on those examples; Scale marketing cites $1.64 per 1,000 | Credits never expire; no subscription required | [ Start with a non-expiring credit pack](https://socialfetch.dev/r/cash20) |

The pay-as-you-go pack is the sensible first paid step for many LinkedIn projects. Subscription prices look cheaper per credit, but only if you actually use the allowance. A $29 subscription that sits unused costs more than a $14 pack you spend over several months.

Refund rules matter before you commit. Social Fetch’s terms allow a refund on the first subscription payment only, requested from support within 30 days. If you used no more than 10% of the included credits, the stated refund is full; otherwise it is based on the unused share, and the subscription ends. Renewals, credit packs, and auto-refill charges are non-refundable once credits are delivered. Test the endpoints you need with free credits before starting a subscription, and treat auto-refill carefully.

[👉 Open Social Fetch and test the 100 free credits first](https://socialfetch.dev/r/cash20)

### What 100 free credits actually buy on LinkedIn

“100 free credits” sounds like 100 profile pulls until you look at endpoint pricing. A standard profile costs 5 credits, so 100 credits nominally cover 20 of them. Before your first purchase, only 5 profile lookups can be paid from that free balance. You can still use the rest of the balance on endpoints such as jobs, posts, organizations, and searches.

Here is a useful first test that fits the pre-purchase restriction and costs exactly 100 credits on paper:

- Five single profile lookups: 25 credits
- Five company pages through the 1-credit v1 company route: 5 credits
- Five keyword people-search pages: 40 credits at 8 credits per page
- Five keyword job-search pages: 30 credits at 6 credits per page

That gives you 80 credits of planned calls, leaving 20 for a company organization lookup at 6 credits plus extras and some breathing room. If you also test email enrichment, remember that a single work-email lookup costs 20 credits—four times a basic profile.

## What socialfetch linkedin access actually gives you

Social Fetch is not LinkedIn’s official API with a different logo. It is a hosted scraper API that reads public LinkedIn pages at request time and returns normalized JSON. You send an API key in the `x-api-key` header. You do not create a LinkedIn developer app, apply for a Marketing Developer Platform product, or ask each person to sign in with LinkedIn OAuth.

One key covers LinkedIn alongside the other platforms Social Fetch supports. Published materials describe 88 platforms and roughly 1,139–1,142 operations; those counts vary slightly across pages because the catalogue is changing. You do not need to care about the exact total unless you are buying it for cross-platform coverage. For LinkedIn work, the useful part is that profiles, companies, jobs, posts, search, groups, schools, and Ad Library data sit under one authentication model and broadly consistent response envelope.

There is a REST API, a TypeScript SDK, an OpenAPI specification, and an MCP server for AI clients. That makes it viable both as plumbing behind an enrichment workflow and as a tool called by an agent. For anything customer-facing, I would still put your own validation, deduplication, and usage ledger between the API and your database.

Here is the simplest profile request:

bash
curl "https://api.socialfetch.dev/v2/linkedin/profiles?handle=reidhoffman" \
  -H "x-api-key: $SOCIALFETCH_API_KEY"


The documented response includes fields such as `entityId`, `handle`, `fullName`, `headline`, `followerCount`, `location`, and positions, wrapped in `data` and `meta`. The `meta` block reports `creditsCharged`, which is what you should log against each request in your own cost tracking.

## LinkedIn credit costs: where a cheap API becomes expensive

The unit price is not the decision. The endpoint mix is. A pipeline that reads profiles is inexpensive relative to one that enriches every profile with email, phone, contact links, and reactions.

| LinkedIn job | Endpoint family | Credits | Practical note |
| --- | --- | ---: | --- |
| One person’s profile | `/v2/linkedin/profiles` | 5 | Headline, experience, education, follower and connection metrics; documented median 1.2 s |
| Up to 50 profiles | `/v2/linkedin/profiles/batch` | Up to 5 each | Batch limit is 50 links; Social Fetch says you pay only for profiles returned |
| Work email | `/v2/linkedin/profiles/email` | 20 | Includes confidence, catch-all flag, and company/domain searched |
| Phone numbers | `/v2/linkedin/profiles/phones` | 30 | Best match first with type and line details; a completed lookup finding no numbers costs 3 credits |
| Websites and listed links | `/v2/linkedin/profiles/contact` | 6 | Useful when you need a company’s own website for identity verification |
| Featured section | `/v2/linkedin/profiles/featured` | 6 | Optional enrichment, not needed for basic lead lists |
| Handle to `entityId` | `/v2/linkedin/people/resolve` | 3 | Often avoidable if another response already gives you the ID |
| Person’s posts | `/v2/linkedin/people/{entityId}/posts` | 3 per page | Requires the person’s `entityId`; documented median 1.1 s |
| Person’s comments | `/v2/linkedin/people/{entityId}/comments` | 3 per page | Page with the cursor rather than assuming one call is the full history |
| Posts a person reacted to | `/v2/linkedin/people/{entityId}/reactions` | 6 per page | More expensive than reading posts they authored |
| Employment history | `/v2/linkedin/people/{entityId}/employment-history` | 3 | Jobs grouped by company |
| Organization or school page | `/v2/linkedin/organizations` | 6 plus opt-in extras | Documented median 1.8 s and 30 s timeout |
| Up to 50 organizations | `/v2/linkedin/organizations/batch` | Up to 9 each | Costs more per organization than the single lookup |
| Company page by URL, v1 | `/v1/linkedin/companies` | 1 | Company pages only; schools and other organization pages should use the organization route |
| Company posts, v1 | `/v1/linkedin/companies/posts` | 1 | Documented median 1.5 s |
| Organization posts, v2 | `/v2/linkedin/organizations/{organizationId}/posts` | 3 per page | Use this v2 family for new organization-based workflows |
| Employee insights | `/v2/linkedin/organizations/{organizationId}/insights` | 6 | Locations, education, functions, and skills; richer than headcount alone |
| One job posting | `/v2/linkedin/jobs/{jobId}` | 3 | Documented median 0.8 s |
| Up to 50 jobs | `/v2/linkedin/jobs/batch` | Up to 3 each | Useful after discovery, not as a substitute for search |
| Keyword job search | `/v2/linkedin/jobs/search` | 6 per page | Documented median 1.5 s |
| Keyword people search | `/v2/linkedin/people/search` | 8 per page | Defaults to 20 results; documented median 0.9 s |
| Keyword company search | `/v2/linkedin/organizations/search` | 8 per page | Filters include name, size, industry, and place |
| Location name to geo ID | `/v2/linkedin/locations/search` | 1 | LinkedIn location filters take numeric geo IDs, not plain place names |
| One post or article by link, v1 | `/v1/linkedin/posts` | 1 | A cheap way to read a known URL |
| Post search by keyword | `/v1/linkedin/posts/search` | 5 per page | Documented median 4.2 s and 20 s timeout |
| Comments on a post | `/v2/linkedin/activities/{activityId}/comments` | 3 per page | Replies to a comment cost 6 per page |
| Who reacted to a post | `/v2/linkedin/activities/{activityId}/reactions` | 8 per page | Reaction-list pulls add up quickly |
| Video post transcript | `/v1/linkedin/posts/transcript` | 5 | Useful for turning video content into searchable text |
| Ad Library lookup or search | `/v1/linkedin/ad-library/...` | 3, or 3 per search page | Supports ad lookup and company/keyword search with filters |

Several search and list responses are paginated with `cursor`. You send `page.nextCursor` back until `page.hasMore` becomes false. Budget per page, not per search. Search pages can hold up to 50 results: people search returns 20 by default, while company and job search return 25, and `count` requests a larger page.

Location filtering is another small tax people miss. First resolve the place to LinkedIn’s numeric geo ID for 1 credit, then reuse that ID rather than paying to resolve it on every run. Sentiment, question, and complaint labels on post search and company posts are described as free when enabled with `labels=true`; enabling a free label is still different from making the underlying request free.

### Three realistic monthly bills

These are arithmetic examples using published credit costs, not measured customer bills. I am assuming one lookup per item and no retries, and I am ignoring pagination where a result fits on one page.

**Example 1: 2,000 profiles enriched lightly**

Pulling 2,000 basic profiles costs `2,000 × 5 = 10,000 credits`. If 1,000 of them also get a work-email lookup, add `1,000 × 20 = 20,000 credits`. The combined job costs 30,000 credits.

That already exceeds Starter’s 18,000-credit allowance and lands between Growth’s 50,000 and PAYG flexibility. On pay-as-you-go, buying 30,000 credits at roughly $14 per 1,000 would imply about $420; exact pack pricing can differ by pack size, so check the checkout table. A Growth subscription at $79 is dramatically cheaper if you truly need 30,000 credits in that month. This is the strongest argument for subscriptions—but only when utilization is high.

**Example 2: 10,000 profiles with email and phone**

Profiles cost 50,000 credits. Emails for all 10,000 cost another 200,000. Phones add 300,000. Total: 550,000 credits, before any phone lookup that finds nothing and still costs 3 credits.

Even on the cheapest published subscription rate, Scale’s 150,000 credits are nowhere near enough. At roughly $1.50 per 1,000 credits, 550,000 credits represent about $825 of effective subscription value, and Scale alone does not cover the month. Buying proportional non-expiring packs would be in the same broad cost neighborhood at the listed pack rates. This is where per-record enrichment economics, not a $29 entry price, determine whether your business case works.

**Example 3: weekly job-market monitoring**

Suppose you run 20 job searches with four pages each every week. That is 80 search pages per week, or about 320 pages over four weeks. At 6 credits per page, search costs 1,920 credits. Fetching 5,000 individual job details adds 15,000 credits. Total: 16,920 credits, which fits Starter’s 18,000 allowance with 1,080 credits left.

That leaves almost no room for retries or extra searches. Starter fits only if you genuinely fetch details for every job you need; often, the fields already returned by search are enough. Avoid re-fetching a detail page for a job ID you have already stored.

## The billing rules that prevent surprise charges

A completed lookup and a successful business outcome are not the same thing. Social Fetch bills a completed lookup that finds nothing. If the profile handle is wrong, the person has no publicly available page at that URL, or a company guess lands on nothing, that can still be a completed request. The documented exception is phone lookup: it costs 3 credits instead of 30 when it finds no numbers.

A service failure is different. Social Fetch states that failures caused by its infrastructure, such as a service-side failure, are not charged. Reconcile your own ledger against completed requests and the API’s `creditsCharged` field rather than counting calls you attempted.

Batch calls also deserve care. Profile batches accept up to 50 links and cost up to 5 credits per link; organization and job batches have their own per-link rates. Social Fetch says batch profile billing is only for profiles returned, but that does not make batching a free deduplication service. Deduplicate URLs on your side, store `entityId`, and cache results for a sensible period.

For existing integrations, `/v1/linkedin` calls continue to work. New work should generally use v2 routes, while deliberately keeping v1 when its price and narrower behavior suit the job. The 1-credit company-page route and 1-credit known-post route are good examples: they are cheaper than several v2 equivalents, but v1 company lookup does not cover schools and other organization pages.

## Data quality traps worth knowing before you build a list

Social Fetch’s own public engineering notes contain some unusually honest warnings about LinkedIn data. They are small samples, not universal error rates, but the operational lessons are sound.

### Guessing company slugs returns plausible wrong answers

In one test, Social Fetch constructed 16 company URLs by guessing handles from company names. Ten returned the intended company, two returned nothing, one returned a page abandoned after a rebrand, and three returned unrelated businesses with similar names. The wrong answers were real, populated pages—not clean errors.

They found signals that helped separate some of the bad matches. All ten correct pages had followers and recent posts. The three unrelated ones had zero followers and no recent posts, and other fields also looked off: one lacked a description, logo, and website, while another linked to an unrelated domain.

Do not resolve company identity by concatenating a name onto a LinkedIn URL at scale. Resolve from a link the company controls, such as the LinkedIn link on its own website, or from an employer link on a profile you already trust. Then verify follower activity, website domain, description, and name together.

### Company size and employee count are different fields

Social Fetch checked 10 correctly identified company pages and found that the printed size band and the count of LinkedIn members listing the company as an employer fell together only twice. One page showed a 51–200 size band while 1,228 people were associated as employees. Another showed 501–1,000 alongside 5,740 associated employees.

These measure different things and can be filled by different mechanisms. If your ideal-customer filter or lead score uses company size, decide explicitly which field it uses and record that choice. Do not treat the size band as a precise headcount or treat associated members as payroll headcount.

### A feed is not automatically a clean ownership sample

Social Fetch’s broader data-quality notes also show why source fields need validation. In an Instagram test, some posts returned for an account were owned by other accounts; averaging without filtering distorted engagement by 36%. That specific test was not LinkedIn, but the principle transfers: for research or lead scoring, verify IDs and ownership relationships instead of assuming every list item belongs to the entity you queried.

## Speed, reliability, and the parts marketing pages gloss over

Social Fetch publishes endpoint-level timings rather than only a generic “fast” claim. The figures on its documentation page are medians of successful calls from December 6–8, 2026, not guarantees for every request:

- Profile lookup: usually 1.2 seconds, with a listed 25-second timeout
- Person posts: usually 1.1 seconds
- People search: usually 0.9 seconds
- Organization lookup: usually 1.8 seconds, with a 30-second timeout
- Job lookup: usually 0.8 seconds
- Job search: usually 1.5 seconds
- Keyword post search: usually 4.2 seconds, with a 20-second timeout

A listed timeout is not the same as the maximum time every network request will take through your stack. Set your own HTTP client timeout slightly above the route’s documented timeout, use bounded retries with backoff, and do not automatically retry requests that may already have completed on the server. For jobs or profiles, an idempotent local job queue is safer than ten parallel “retry until it works” workers.

An independent December 2026 assessment by Anchor Terminal rated Social Fetch 60.6/100, or grade C, and labelled it not agent-ready. Its reliability subscore was 80 and schema/documentation subscore 79, while performance and task success were not lab-tested. The assessment also noted things it could not independently verify, including the full OpenAPI contents, MCP tool definitions, signup flow, and free-credit experience.

The same assessment flagged inconsistent public availability figures. The homepage cited 99.8% uptime, while status-page components it read showed 99.997% for an API component and 99.028% for a Social data API component over 90 days. It also observed that 60-day and 90-day figures matched on every component, which suggested the page might hold less than 90 days of history.

None of that proves the API is unreliable. It does mean you should not buy on a single uptime badge. Run your own canary checks during the free-credit trial and first paid week, and measure completion rate, `lookupStatus`, latency, and credits spent per accepted record.

Customer reviews do not add much statistical confidence yet. Trustpilot showed 3.7 from one review, and Product Hunt showed 5.0 from one review. The Product Hunt reviewer said the service replaced an in-house workflow and preferred it to Apify for simplicity, a TypeScript SDK, and credit-based billing. That is relevant anecdotal evidence, but one or two reviews cannot establish support quality at renewal or reliability at your volume.

The business itself is relatively young and small. Pricing documentation and company information identify the operator as Social Freak Ltd, company number 14659411, registered in England and Wales, with support at `support@socialfetch.dev`. Public profiles describe a small team; Anchor Terminal’s review noted that leadership information was only partly verified. If this will feed a revenue-critical system, email support before subscribing with your expected request volume, timeout behavior, and refund questions. Keep that correspondence.

## The compliance issue you cannot delegate away

LinkedIn’s User Agreement restrictions on scraping are not a footnote here. Anchor Terminal deducted 15 points for platform-terms risk, citing Social Fetch’s own comparison material acknowledging that LinkedIn’s agreement forbids scraping. Social Fetch’s position is that it never logs in and returns public data. Those restrictions do not necessarily disappear merely because a page is public or no login was used.

Social Fetch’s terms leave compliance with third-party platform terms to the customer. Returned data may also be subject to third-party rights; its terms give you a limited right to use the service for your business or applications, not ownership of the underlying LinkedIn content.

That distinction determines who should buy. Reading public pages for your own internal research carries a different operational exposure from building a product that republishes profiles, selling downloadable people databases, or promising customers rights to LinkedIn content that neither you nor Social Fetch owns. Have counsel review your exact use, geography, retention, and redistribution plan if the data will leave your internal systems. This is a business-risk point, not a reason to panic—and not something a no-login API key eliminates.

For privacy, Social Fetch’s policy states that it does not sell API request/result data or use it to train machine-learning models. API logs are kept for about 30 days, with zero retention available to paying accounts. Its web “Ask” route sends page text and your question to an AI provider, so do not assume an AI-interface feature has the same data path as a plain API call.

## Social Fetch versus official LinkedIn API access and other scraping tools

| Route | Best fit | Main trade-off |
| --- | --- | --- |
| LinkedIn’s official APIs and partner products | Apps built around LinkedIn-authorized members, approved partner features, and LinkedIn’s own auth model | Access depends on application review and approved scopes; it was never a general open route to look up any public profile |
| Social Fetch | Public profiles, companies, jobs, posts, search, and ads returned as JSON without partner approval or member OAuth | Per-credit costs, no-result billing, data-validation work, and platform-terms risk |
| Your own scrapers and proxy infrastructure | Teams with unusual extraction requirements and engineers already experienced in maintaining scraping systems | Ongoing maintenance, proxy and anti-bot handling, monitoring, and the same platform-terms questions |
| A broader scraping platform such as Apify | Teams that prefer ready-made actors or broader marketplace workflows and are comfortable comparing actor pricing and runtime costs | Setup and pricing can be more granular; simplicity depends on the specific actor and workflow |

Choose official LinkedIn access when you need what only LinkedIn’s authorized products provide. Do not spend months seeking partner approval for a project that only needs public company pages and job postings—Social Fetch’s own notes make a sensible point that these are different products on different timelines.

Choose Social Fetch when speed of integration matters, public-page data is enough, and normalized JSON across several social platforms saves you maintenance. Pay-as-you-go is especially attractive for sporadic research, one-off market mapping, and agent tools with irregular traffic.

It is a weaker fit for a business that needs guaranteed contractual rights to redistribute profile data, deterministic completeness, or very large amounts of email and phone enrichment with no tolerance for per-credit economics. At 20 credits for email and 30 for phone numbers, enrichment cost can dominate the project long before API integration does.

## How I would test it before paying

1. **Use the free account and 100 credits without entering a card.** Work within the five-profile pre-purchase limit and spend the rest on the endpoints your real workflow needs.
2. **Test real inputs, not just Reid Hoffman’s handle.** Use obscure titles, job keywords, companies with ambiguous names, schools, location filters, and URLs that no longer exist.
3. **Measure accepted records, not responses.** Divide credits charged by records that pass your validation rules. A cheap 5-credit lookup that gives you the wrong company is expensive.
4. **Verify company identity from owned links.** Pull the LinkedIn URL from the company’s own website, then check domain, description, followers, and recent activity.
5. **Check pagination and default result counts.** Request `count` deliberately, follow `nextCursor`, and calculate the full-page cost before running a search job.
6. **Test timeout and failure handling.** Log request IDs, `lookupStatus`, and `creditsCharged`. Build a local record cache before scaling batch calls.
7. **Only then choose a plan.** Use PAYG if monthly demand fluctuates or credits need to last. Choose a monthly subscription only after a four-week forecast fits comfortably inside the allowance. Avoid annual billing until you have a renewal-free reason to believe usage will persist.

If you are ready to run that trial rather than read another feature list, start here:

[👉 Create a Social Fetch account and start with 100 free LinkedIn-usable credits](https://socialfetch.dev/r/cash20)

The bottom line on **socialfetch linkedin** access is simple. It is a practical, developer-friendly way to turn public LinkedIn pages into JSON quickly, and its $14 non-expiring entry pack makes experimentation cheap. The value is strong for profile, job, company-page, and post workflows when you validate identity and avoid unnecessary enrichment. It becomes a poor deal when you assume every call succeeds in business terms, confuse v1 and v2 pricing, or buy an annual plan before discovering that your real cost comes from emails, phones, search pages, and wrong-company lookups.
