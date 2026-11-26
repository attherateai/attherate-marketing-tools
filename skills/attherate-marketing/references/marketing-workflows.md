# AtTheRate marketing workflows

These questions are already worked out on the server: code reads the data, does the sums and writes the answer. Do not look up the workspace's accounts or cards first.

## Call

Call `run_marketing_workflow` once, before any other read:

| The question is about | `workflow` | Reads |
|---|---|---|
| How did Amazon Ads do in the last 30 days? Complete Amazon board with source availability, including every part of this question. | `amazon_ad_performance` | workspace |
| Why did Amazon sales change this week against last week? Complete Amazon board with source availability, including every part of this question. | `amazon_spend_change` | workspace |
| Which Amazon accounts had spend, and which are idle? Complete Amazon board with source availability, including every part of this question. | `amazon_accounts_with_spend` | workspace |
| What are my biggest Amazon campaigns, and what drags the top one down? Complete Amazon board with source availability, including every part of this question. | `amazon_top_campaigns` | workspace |
| Which Amazon campaigns lose money, and what would pausing them save? Complete Amazon board with source availability, including every part of this question. | `amazon_wasted_campaigns` | workspace |
| Which search terms should I add as negatives on Amazon? Is that the full picture? Complete Amazon board with source availability, including every part of this question. | `amazon_wasted_search_terms` | workspace |
| Which Amazon keywords should move: bids up, bids down, and terms to make exact? Complete Amazon board with source availability, including every part of this question. | `amazon_keyword_moves` | workspace |
| What are my top ASINs by ad sales, and which spend without returning? Complete Amazon board with source availability, including every part of this question. | `amazon_top_asins` | workspace |
| Is top of search worth its extra cost on Amazon? Complete Amazon board with source availability, including every part of this question. | `amazon_placements` | workspace |
| A client wants to add budget on Amazon. Where should it go? Complete Amazon board with source availability, including every part of this question. | `amazon_budget` | workspace |
| What does AMC say our ads really drove? Complete Amazon board with source availability, including every part of this question. | `amazon_amc_attribution` | workspace |
| What does a new customer cost us on Amazon? Complete Amazon board with source availability, including every part of this question. | `amazon_new_to_brand_cost` | workspace |
| Are we showing ads to the same people too often? Complete Amazon board with source availability, including every part of this question. | `amazon_amc_reach_frequency` | workspace |
| What paths do people take before they buy? Complete Amazon board with source availability, including every part of this question. | `amazon_amc_paths` | workspace |
| How do shoppers move from viewing to buying for our top ASIN? Complete Amazon board with source availability, including every part of this question. | `amazon_amc_customers` | workspace |
| Should we run day-parting on Amazon, and on which hours? Complete Amazon board with source availability, including every part of this question. | `amazon_amc_dayparting` | workspace |
| Which audiences could we activate from AMC? Complete Amazon board with source availability, including every part of this question. | `amazon_amc_audiences` | workspace |
| Which search terms look wasted in the console but lead to purchases in AMC? Complete Amazon board with source availability, including every part of this question. | `amazon_search_terms_vs_amc` | workspace |
| Are we advertising ASINs that are out of stock, and what is our TACoS? Complete Amazon board with source availability, including every part of this question. | `amazon_retail_coverage` | workspace |
| Are we advertising ASINs that are out of stock, and what is our TACoS? Complete Amazon board with source availability, including every part of this question. | `amazon_retail_connected` | workspace |
| Give me the monthly AMC summary and what to do next. Complete Amazon board with source availability, including every part of this question. | `amazon_amc_next_steps` | workspace |
| Which ad groups and product targets pull ROAS down on Amazon? Complete Amazon board with source availability, including every part of this question. | `amazon_ad_groups` | workspace |
| Where does my Amazon search-term spend go: our brand, generic terms or rival brands? Complete Amazon board with source availability, including every part of this question. | `amazon_search_terms` | workspace |
| How is our share of voice on Amazon against competitors this week? Complete Amazon board with source availability, including every part of this question. | `amazon_share_of_voice` | workspace |
| Amazon monthly spend and ad-attributed revenue pacing, forecast totals and target gaps. Spend is a ceiling; revenue is a minimum goal. Uses completed days and verified account currency. | `amazon_budget_pacing` | workspace |
| Amazon intraday traffic and conversions, hours, weekdays, daypart schedules and time-of-day ROAS. | `amazon_intraday` | workspace |
| Amazon digital shelf, advertised product listing availability, ratings, reviews and observed prices. | `amazon_digital_shelf` | workspace |
| Amazon retail stock, buy box, total sales, TACoS and contribution estimates with an explicitly supplied gross margin. | `amazon_profitability` | workspace |
| Compare Amazon Ads with Google and Meta across the same dates, keeping accounts, attribution and currencies separate. | `amazon_cross_platform` | workspace |
| Build a multi-step Amazon review: pacing, retail stock and hourly delivery, retaining completed stages if another source fails. | `amazon_optimization_plan` | workspace |
| Which connected Flipkart accounts or sellers are not running ads, and ranking those non-advertisers by potential. | `flipkart_accounts_not_advertising` | workspace |
| What opportunities a Flipkart seller has, what to talk about on a call to unlock more spend, and an opportunity plan or first campaigns for a seller not running ads. | `flipkart_seller_opportunities` | workspace, needs a named brand, account or category |
| A Flipkart seller agreed to add budget: where to spend the added amount, with specific campaigns and what to tell them. | `flipkart_added_budget` | workspace, needs a named brand, account or category |
| Which Flipkart campaigns waste budget: the most spend with a ROAS below 1, across the workspace or one seller. | `flipkart_wasted_campaigns` | workspace |
| What changed in Flipkart ad spend, sales and ROAS this week against last week, or between two periods, and which sellers moved most. | `flipkart_spend_change` | workspace |
| Diagnose a Flipkart workspace: what needs attention across accounts not advertising, recent changes in ROAS, and campaigns losing money. | `flipkart_workspace_attention` | workspace |
| Amazon Ads spend or sales by day: the daily trend, and which day spent or sold the most or the least. | `amazon_daily_trend` | workspace |
| Which Amazon campaigns or keywords gained or lost the most sales or spend between two periods, such as October against September, or this week against last week. | `amazon_campaign_changes` | workspace |
| Amazon Sponsored Products keywords: which get clicks but no orders, which keywords to bid up or bid down, and how exact, phrase and broad match compare. | `amazon_keywords` | workspace |
| Amazon product targeting: which ASIN, category and auto targets waste spend with no sales, and which earn the most. | `amazon_product_targets` | workspace |
| Amazon campaigns with many impressions but few clicks: the lowest click-through rates, by campaign. | `amazon_low_ctr_campaigns` | workspace |
| Amazon advertised ASINs and SKUs in detail: one ASIN's ROAS and ACoS, ASINs that cost more than they return, ASINs with a high ROAS on little spend, which SKUs or ASINs sell the most units, ASINs advertised in many campaigns, and Sponsored Display ASINs. | `amazon_asin_breakdown` | workspace |
| Amazon campaign daily budgets: which campaigns use most of their budget or run out, high-ROAS campaigns limited by budget, where to add budget, and where to move money from weak campaigns to strong ones. | `amazon_budget_use` | workspace |
| One Amazon Marketing Cloud (AMC) report: AMC sales by channel and against the console, first and last touch, clicks against views, reach and frequency, frequency response, paths and days to purchase, repeat buyers, order value bands, AMC search terms, intent depth, hours of the day, new-to-brand by hour, the ASIN funnel, ASINs bought together, audience segments, gift intent, and whether lapsed-buyer, DSP overlap, Subscribe & Save or day-of-week reports exist. | `amazon_amc_report` | workspace |
| Why Amazon Ads ACOS, ROAS, sales or spend went up or down between two periods: which campaigns drove it, then the placements, keywords or targets and search terms inside them. | `amazon_metric_change` | workspace |
| Amazon Ads conversion rate (orders per click) between two periods: where it fell, by campaign, placement and keyword, and whether the clicks are too few to trust. | `amazon_cvr_change` | workspace |
| New Amazon keyword, ASIN and category targets to add: converting search terms, AMC search terms and Amazon recommendations not yet targeted, with the evidence and a suggested match type. | `amazon_target_discovery` | workspace |
| Amazon search-term spend and ACoS split into brand, generic and competitor terms, using the brand and rival names given or saved for the account. | `amazon_term_classes` | workspace, needs a named brand, account or category |
| Which channels or sources bring leads or sign-ups: ads, social, organic, SEO, direct, attribution, or whether ROAS can be calculated. | `what_drives_leads` | website |
| What ads brought to the website, cost per lead on the site, or whether to spend more or less on ads. | `is_ad_spend_working` | website |
| Whether first-party or website tracking data agrees with Google Analytics or GA4 on sessions, page views or bounce rate. | `compare_first_party_ga` | website |
| Purchase revenue on the website or on part of it, and which channel drove it. | `revenue_by_channel` | website |
| The most visited or most viewed pages of the website. | `top_pages` | website |
| Which landing or entry pages bring the most leads or sign-ups. | `landing_pages_by_leads` | website |
| Which countries or devices the visitors of the website come from. | `audience` | website |
| Which ad campaigns, UTM campaigns, social posts and email campaigns brought visitors and leads to the website, by name; tagged sessions in total; which ads spent, posts published or emails sent with no site visits; UTM campaigns not in a connected ad account; and links with broken or unfilled UTM campaign tags. | `campaigns_on_site` | website |
| How traffic, sessions, page views or leads changed compared with an earlier period. | `compare_periods` | website |
| Which pages differ between first-party data and Google Analytics. | `compare_pages_with_ga` | website |
| Which traffic sources or channels differ between first-party data and Google Analytics. | `compare_sources_with_ga` | website |
| Whether website tracking is working, data is still arriving, or the tracking shows problems. Not technical SEO (seo_audit_priorities). | `tracking_health` | website |
| Spend, clicks, cost per click, conversions or ROAS on Google Ads or Meta Ads across the workspace's ad accounts, not tied to a website. | `ad_performance` | workspace |
| The biggest Google Ads or Meta Ads campaigns by spend across the workspace's ad accounts. | `top_ad_campaigns` | workspace |
| How fresh or up to date Google Ads and Meta Ads data is, and when each ad account last has data or spend. | `ad_data_freshness` | workspace |
| How Google Ads or Meta Ads spend changed between two periods, such as month on month, across ad accounts. | `ad_spend_change` | workspace |
| Which connected Google Ads or Meta Ads accounts had spend, which are idle, and how many had none. | `ad_accounts_with_spend` | workspace |
| How video ads compare with image ads (static, picture, catalogue or carousel ads): spend, impressions, clicks, click-through rate, cost per click and video view share by creative format on Meta, or how video ads or image ads are doing overall. | `creative_format_performance` | workspace |
| The top or best video ads and the top image ads on Meta by spend, with each ad's click-through rate, cost per click and video view share: which creatives, ads, videos or images lead. | `creative_top_ads` | workspace |
| Which Meta ads or creatives are getting tired, fatigued, worn out or stale: click-through rate in the last days well below the weeks before, so the creative needs refreshing or replacing. | `creative_fatigue` | workspace |
| What new creatives to make next for Meta ads, images or videos, and which ads to replace or refresh: a creative plan, creative brief or refresh plan worked out from which ads are tired and how video and image ads are doing. A question about what to make, not a request to make or generate it. | `creative_refresh_plan` | workspace |
| What is in the workspace's creative library: how many saved images and videos, how many were AI-generated, how many were added lately or are attached to campaigns, saved characters, and how many images and videos the creative studio made, has in progress or failed to make. | `creative_library_status` | workspace |
| How many organic social posts there are in total, by status (scheduled, published, draft, failed) and by platform, posts published each month, posts on more than one platform or with media, and whether scheduled posts are overdue or stuck. | `social_post_status` | workspace |
| Why organic social posts failed to publish, and what the failures have in common. | `social_publish_failures` | workspace |
| Which organic social accounts are connected (Facebook, Instagram, LinkedIn, X, TikTok, YouTube, Pinterest, Threads), how many on each platform, followers, subscribers and how each account did in the last 30 days, and which have no synced insights. | `social_accounts_overview` | workspace |
| How many accounts are connected to the workspace, which platforms and how many on each (ads, marketplaces, analytics, social, email, CRM, stores), whether a platform such as HubSpot or Flipkart is connected, and how many ad accounts on each platform are running ads or not running ads, by their ad status over the last 30 days. | `connected_accounts_summary` | workspace |
| How many email campaigns there are by status (draft, scheduled, sending, sent), how many SMS campaigns, which are stuck in sending, the newest campaign, how a named email campaign did, and the overall open and click rate of sent campaigns. | `email_campaign_overview` | workspace |
| Whether draft email campaigns, or a named email campaign, are ready to send, which preflight checks block them (audience, domain authentication, spam rate), the most common reason drafts cannot send, and what to fix first in email. | `email_send_readiness` | workspace |
| What is set up for sending email: how many sending email accounts, which sending domains are verified or failed verification, which email lists exist and how many members they have, and whether there are any segments. | `email_sending_setup` | workspace |
| Which marketplaces or scrapers have current market data, and how old the stored market data is. | `market_data_coverage` | workspace |
| Which brands lead a product category or shelf on a marketplace, and how their prices, stock and position compare. | `market_category_brands` | workspace, needs a named brand, account or category |
| How a brand is doing on a marketplace: its products, price, availability by city, and what changed since the last snapshot. | `market_brand_snapshot` | workspace, needs a named brand, account or category |
| Total spend, sales and ROAS on Blinkit ads for one advertiser account over a period. | `blinkit_ad_performance` | workspace, needs a named brand, account or category |
| Which Blinkit keywords spent the most with a ROAS below 1, or wasted the most money. | `blinkit_wasted_keywords` | workspace, needs a named brand, account or category |
| How Blinkit keywords naming the advertiser's own brand compare with keywords naming rival brands, on spend and ROAS. | `blinkit_brand_vs_rival_keywords` | workspace, needs a named brand, account or category |
| Top Google Ads search terms by spend, and which search terms spent money with no conversions. | `google_search_terms` | workspace |
| Where rival brands are low on stock on a marketplace shelf compared with a brand, city by city. | `market_rival_stock` | workspace, needs a named brand, account or category |
| Compare Blinkit ad spend and ROAS by city with a brand's stock in the market data, to see where budget could move between cities. | `market_ads_city_budget` | workspace, needs a named brand, account or category |
| A brand's products that are cheaper than their pack size's median, in stock, and ranking worse than that pack size: candidates to raise bids on. | `market_bid_candidates` | workspace, needs a named brand, account or category |
| Blinkit keywords with a strong ROAS on small spend, next to how many products and brands compete for that term on the shelf: where to test more budget. | `market_thin_competition` | workspace, needs a named brand, account or category |
| What changed for a brand on one marketplace shelf between the two latest or named snapshots: products, stock, price, position, and which products came and went. | `market_brand_weekly_change` | workspace, needs a named brand, account or category |
| A weekly brief for a brand putting together what changed in the market, where rivals are weak, and which Blinkit ad spend to review. | `market_ads_weekly_brief` | workspace, needs a named brand, account or category |
| Which rival brands from a marketplace shelf appear in the workspace's Google Ads search terms. | `google_rival_search_terms` | workspace, needs a named brand, account or category |
| Compare Google Ads or Meta Ads spend by city or region with a brand's stock in the market data. | `market_ads_region_budget` | workspace, needs a named brand, account or category |
| How many notification vitals or alerts are configured and active, which metric or ad platform most watch, which are leftover tests, and which run every minute. Not live performance anomalies. | `vitals_overview` | workspace |
| How many automation rules are configured and active, what they do by action, which platforms they run on, which are leftover tests, which can raise a bid or budget without a cap, and which are active past their end date. Not which rules ran. | `rules_overview` | workspace |
| Monitoring coverage: which or how many connected ad, marketplace and analytics accounts have no vital (alert) or automation rule watching them, by platform; which platforms have no monitoring at all; whether all accounts on a platform are covered; vitals or rules pointing at accounts that are no longer connected (orphaned); monitor items set up with the wrong platform for their account; and how many vitals and rules are paused or past their end date. | `monitor_coverage` | workspace |
| Workspace health check, for the whole workspace and not the SEO of one website (seo_audit_priorities): is anything broken or not working in the workspace, what to fix first, sab kuch theek hai. Email drafts that cannot send and unverified sending domains, social posts failing to publish or needing reconnection, social accounts not syncing insights, ad accounts not running or with stale data, and accounts no vital or rule watches, in one answer. | `workspace_health_check` | workspace |
| SEO setup across the workspace: which SEO projects exist, whether Search Console and Google Analytics are connected, whether a site audit has run and how long ago, whether keywords are rank tracked, what is still missing from SEO setup. Not what the audit found (seo_audit_priorities) and not ranking changes (seo_rank_changes). | `seo_setup_status` | workspace |
| What the latest SEO site audit found and what to fix first on a website or named domain: how healthy a site is technically, technical SEO problems, broken links, missing titles or descriptions, redirects, how healthy the site is, critical issues, pages the crawler could not read, Lighthouse scores. Reads the stored audit and never starts one. | `seo_audit_priorities` | workspace |
| Google rank tracking movement for tracked keywords: which keywords went up or down, rankings gained or lost, keywords that dropped out, keywords close to page one (positions 11 to 20), how rankings changed this week or this month. Organic search positions, not paid search terms. Reads stored checks and never starts one. | `seo_rank_changes` | workspace |
| Website visitors and leads by country or device set against Google Ads and Meta Ads spend by country or device: whether ad spend goes where leads come from, which countries bring visitors without ad spend, and why a cost per lead by country or city cannot be worked out. Not for visitors alone, or for campaigns by name. | `site_leads_vs_ad_spend` | website |
| Organic social posts that failed or only partly published, the error category and whether they are being retried automatically, posts waiting for approval or rejected, and whether failed posts reached some accounts. | `publishing_problems` | workspace |
| The organic social publishing queue: scheduled posts and what is overdue, the weekly posting queues and their next free slots, duplicate protection and idempotency keys, and how many TikTok posts went out in the last day against its daily limit. | `publishing_queue` | workspace |
| Which connected organic social accounts need reconnecting because their connection expired or is about to, so posts to them will fail. | `social_reconnect_needed` | workspace |
| The social inbox: unread threads by platform, open comments, messages or reviews that have gone unanswered for some hours, and reviews waiting for a reply with their ratings. | `inbox_health` | workspace |
| Inbox auto-reply rules and DM workflows: how many are on and how often they matched or ran, runs that failed or are stuck, and webhook delivery failures and dead letters for the inbox, email and ATR Links webhooks. | `inbox_automation_health` | workspace |
| WhatsApp Business health: connected numbers and their quality rating, messaging limit tier and account status, message template statuses (approved, pending, rejected, paused) and quality, and recent account alerts. | `whatsapp_health` | workspace |
| The SMS and RCS inbox backlog (unread inbound messages and how long they have waited, failed replies) and whether Telegram, Slack and Discord accounts are connected, disconnected or in error, with their unread backlog. | `messaging_channels_health` | workspace |
| Connector health: connected Gmail, Outlook and IMAP mailboxes and whether any is in error or revoked, the HubSpot connection and how fresh its last sync is, and the CMS connections (WordPress, Webflow, Wix, Squarespace) blog posts would publish to. | `connector_health` | workspace |
| Ad review status: which ads are disapproved, limited or still in review on Meta, Google, LinkedIn, TikTok, X, Pinterest, Reddit, OpenAI and Microsoft Ads, which were newly flagged or recovered in a period, and why. | `ad_review_status_changes` | workspace |
| Lead-form submissions pulled from ad networks (Meta Lead Ads, Google lead forms, TikTok instant forms): how many leads per network in a period, from how many forms, and when the latest arrived. | `ad_leads_by_network` | workspace |
| Which campaigns will run out of daily budget today, or already hit it, on any ad platform (Amazon, Flipkart, Blinkit, Zepto, Instamart, Google, Meta, Myntra): budget run-out forecast, when each runs out, campaigns capped yesterday, budget pacing today. | `budget_runout` | workspace |
| Amazon Ads results by hour of day: the best and worst hours for ROAS or conversions, when to raise or lower bids during the day, whether dayparting would help, in each account’s own time zone. | `amazon_best_hours` | workspace |
| Amazon search terms that convert and should become exact keywords (keyword harvesting), with suggested bids, and which source ad groups would get them as negatives; search terms not yet targeted as keywords. | `amazon_harvest_candidates` | workspace |
| Which advertised Amazon or Flipkart products make or lose money after ad spend: profit after ads, break-even ACoS against actual ACoS, products with ads above break-even, products missing cost data (unit economics). | `product_profit_after_ads` | workspace |
| Share of voice on Amazon or Flipkart search: our brand’s share of the tracked keywords (sponsored and organic) against competitor brands, and how it changed; digital shelf keyword sets. | `share_of_voice` | workspace |
| Which competitor brand is gaining share of voice on my best-converting keywords: rival brands ranked by how much page-one share they gained over the latest period against the one before, weighted by each tracked keyword’s own conversion from the linked ad accounts, with the evidence; competitor visibility gain on Amazon or Flipkart search. | `sov_competitor_gains` | workspace |
| Our visibility on one tracked search keyword by hour of day on Amazon or Flipkart: share of voice and organic rank for each hour, the best and weakest hours, hourly share of voice tracking. | `sov_hourly_visibility` | workspace |
| Amazon DSP campaign pacing: which DSP campaigns are ahead of or behind their flight budget, on track, and how many bid or budget changes are suggested. | `amazon_dsp_pacing` | workspace |
| Amazon bid optimizer goals: each saved target ACoS or ROAS against the actual result over its lookback, whether the account is on target, and how many bids the next run would raise or lower. | `amazon_bid_goal_status` | workspace |
| Ads still spending on Amazon or Flipkart products that are out of stock, or on Amazon products that lost the buy box; whether retail-aware automation (stock and buy box rules) is on. | `retail_aware_status` | workspace |
| Upcoming sale events (Prime Day, Big Billion Days, Diwali, Great Indian Festival and others) and whether budget plans are set up for them: each plan’s status, dates, ramp-up, and its campaigns by platform. | `sale_event_readiness` | workspace |
| Amazon Sponsored Ads and Amazon DSP together: spend, sales or attributed purchases and ROAS side by side for the same period and brand, with where the attribution windows differ. | `amazon_ads_dsp_combined` | workspace |
| Which Amazon audiences deserve more budget: DSP audiences and AMC audience segments ranked by conversion rate, new-to-brand share and cost, with a recommended spend shift and the evidence. Recommends only. | `amazon_audience_priority` | workspace |
| Where the next marketing rupee should go across connected ad platforms: platforms and campaigns ranked by extra sales per extra rupee, a suggested split of a stated extra budget (an extra 1 lakh), with confidence and what could not be read. | `next_marketing_dollar` | workspace |
| Sales are down this week (or by a stated percent): diagnose across marketplaces, ads and D2C store orders, what changed where and by how much, the likely cause, and recommended fixes marked as preparable for approval or advice only. | `sales_drop_diagnosis` | workspace |
| Ads running into stock-outs, lost buy box or a price disadvantage across Amazon, Flipkart and Blinkit: advertised products and cities where ad spend meets low stock or higher prices than peers, with the spend at risk and which of stock, price, promo and rank could not be read. | `retail_aware_channels` | workspace |

A workflow that reads the workspace needs no website. One that reads a website finds it itself when one site is connected.

If you are not sure which workflow fits, pass `question` with the person's words instead of `workflow`. Pass `question` as well when you do name a workflow.

## Arguments

- `hostname`: only if the person names a site.
- `start` and `end`: `YYYY-MM-DD`, both or neither. Left out, the last 30 whole days.
- `compare_start` and `compare_end`: only when the person names the earlier period. It defaults to the same length just before.
- `platform`: `google` or `meta`, only if the person asks about one ad platform.
- `account`: the ad account, seller, email campaign or SEO project the person names, by name.
- `monthly_budget`, `monthly_revenue_target`, `budget_currency`: only explicit Amazon-scoped monthly targets in their stated currency. Spend is a ceiling; ad-attributed revenue is a minimum. Use `amazon_budget_pacing` for the calculation, preserve its separate verdicts, and do not substitute total retail sales or assume an unknown account currency. These inputs do not save targets.
- `brand`, `rivals`, `category`, `city`, `marketplace`, `min_spend`, `amount`: whatever the person names. If several shelves match a category, ask which one, then call again with its exact name.
- `page_family`: only if the person names part of the site: `brand`, `tools`, `marketplace` or `blog`.

## Report the result

1. Give `answer` as written. Do not recalculate or round its figures.
2. Add `warnings`, then the `notes` that bear on the question.
3. Follow `rules`. In particular, do not add a currency symbol, and do not guess a cause the result does not state.
4. Do not give a spending recommendation beyond what `answer` says.
5. Name accounts, campaigns and posts by their names, never by their IDs.
6. Offer `followups` if they are useful.

Do not call another tool to confirm the figures: they come from the same data.

## Not available is not zero

Where an answer says "not available", the data the question needs is not stored. Where it says "none" or "not connected", the workspace has nothing there. Report that as written. Never turn "not available" into 0, "all clear" or "healthy", and never guess a count, a time or a cause the answer does not give.

## When the result asks for something else

- `handoff: true`: no workflow fits. Answer with the other tools. If it lists `workflows`, one of those fits better.
- A named retail comparison may hand off to scoped reads and list `connected_named_accounts`. Check every named platform. An Amazon-only account lookup cannot establish whether Blinkit or another retail source is connected. Preserve available source evidence even when a product mapping or another source is missing.
- `needs_input: hostname`: ask which of `websites` the person means, then call again.
- The tool refuses a `workflow` name: this deployment does not offer that one. Call again with only `question`.
- A follow-up no workflow covers: answer it with the other tools, starting from `facts`.

A workflow never changes anything. If the person wants a change, prepare it with a change tool, which saves a preview for their approval in AtTheRate: `amazon_harvest_keywords` (converting search terms to exact keywords), `amazon_graduate_targets` (converting terms into exact-match targets, pausing their source), `amazon_placement_adjust` (placement modifiers by campaign), `amazon_apply_bid_changes` (listed bid changes), `add_amazon_negative_keywords` (negatives).
