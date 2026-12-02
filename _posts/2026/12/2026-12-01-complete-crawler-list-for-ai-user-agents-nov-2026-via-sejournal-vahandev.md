---
layout: post
title: "Complete Crawler List For AI User-Agents (Nov 2026) via @sejournal, @vahandev"
date: 2026-12-01T20:00:22+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-01/Complete Crawler List For AI User-Agents (Nov 2026) via @sejournal, @vahandev.md"
original_url: "https://www.searchenginejournal.com/complete-crawler-list-for-ai-user-agents-nov-2026/588766/"
author: "Vahan Petrosyan"
categories:
  - "AI Search"
  - "Analytics & Data"
  - "Technical SEO"
  - "_src_search-engine-journal"
---

# Complete Crawler List For AI User-Agents (Nov 2026) via @sejournal, @vahandev

- Source: Search Engine Journal
- Published: 2026-12-01
- URL: https://www.searchenginejournal.com/complete-crawler-list-for-ai-user-agents-nov-2026/588766/
- Author: Vahan Petrosyan
- Categories: AI Search, Analytics & Data, Technical SEO

## RSS 摘要

Control AI visibility and server strain with a log-validated index of bots, complete with user-agent strings, official IP ranges, crawl rates, and allowlist/block best practices. The post Complete Crawler List For AI User-Agents (Nov 2026) appeared first on Search Engine Journal .

## 原文正文

Complete Crawler List For AI User-Agents (Nov 2026) Skip to content

Webinar: Scaling AI Agents For AEO? Learn Which Data Gaps To Fix First.

Save Your Spot

- SEJ

- ⋅

- AI Search

## Complete Crawler List For AI User-Agents (Nov 2026)

Control AI visibility and server strain with a log-validated index of bots, complete with user-agent strings, official IP ranges, crawl rates, and allowlist/block best practices.

When customers use AI agents to compare products or research services, those agents need to access relevant websites. Blocking legitimate crawlers could leave your business out of the information they use and cost you potential customers.

That access needs to be managed carefully because unmonitored AI crawlers can send excessive requests, strain servers, cause outages, and increase hosting costs.

Identifying these crawlers isn’t always straightforward. Not all AI agents use recognizable user-agent strings, so we matched the crawlers in this list against SEJ’s server logs or provider documentation. We’ve labeled estimated user agents separately from activity verified by IP address.

Cloudflare CEO Matthew Prince said in June 2026 that bot traffic had passed human traffic for the first time, months ahead of his earlier 2027 prediction. So, start becoming familiar with these new crawlers.

The table below explains what each crawler does, how it identifies itself, and what verification options are available. Use it to plan crawler access and manage your server without inadvertently blocking legitimate AI crawlers.

### AI Crawler List (November 2026)

Name

Purpose

Crawls/day

IP Verification

Robots.txt: Block A Folder

Full User Agent / Reference

GPTBot

Collects potential OpenAI training data

790

Official IP list

User-agent: GPTBot Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)

ChatGPT-User

Fetches pages for ChatGPT users

11,100

Official IP list

User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control.

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ChatGPT-User/1.0; +https://openai.com/bot

OAI-SearchBot

Indexes pages for ChatGPT search

4,400

Official IP list

User-agent: OAI-SearchBot Disallow: /private-folder/

Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36; compatible; OAI-SearchBot/1.4; +https://openai.com/searchbot

OAI-AdsBot

Checks ChatGPT ad landing pages

< 1

Official IP list

User-agent: OAI-AdsBot Disallow: /private-folder/

Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Safari/537.36 (compatible; OAI-AdsBot/1.0; +https://openai.com/adsbot)

ClaudeBot

Collects Claude model training data

2,000

Official IP list

User-agent: ClaudeBot Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; ClaudeBot/1.0; +claudebot@anthropic.com)

Claude-User

Fetches pages for Claude users

5,100

Official crawler IP list

Official outbound ranges

Claude Code requests from users’ own devices remain unverified.

User-agent: Claude-User Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Claude-User/1.0; +claude-user@anthropic.com)

Claude-SearchBot

Indexes pages for Claude search

< 1

Official IP list

No matching verified requests in this window.

User-agent: Claude-SearchBot Disallow: /private-folder/

Claude-SearchBot

Published token; full-user-agent observation not refreshed.

Claude-Agent

Browses for users on Anthropic’s servers

Not measured

Official IP list (SAIL)

Match the Claude-Agent service; this is separate from Anthropic’s crawler feed.

Manage hosted-browser access separately from the three crawler tokens. The cited page does not specify a robots.txt policy.

Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko; compatible; Claude-Agent/1.0) Chrome/154.0.0.0 Safari/537.36

Official example, not an IP-verified SEJ observation. Other browser-version details may change.

Google-CloudVertexBot

Owner-requested crawls for Vertex AI

< 1

Official IP list

No matching verified requests in this window.

User-agent: Google-CloudVertexBot Disallow: /private-folder/

Google-CloudVertexBot

Published token; full-user-agent observation not refreshed.

Google-Extended

Signals Gemini training and grounding preferences

Not applicable

No independent requests or IP list.

User-agent: Google-Extended Disallow: /private-folder/

Not applicable: robots.txt usage-control token; no separate HTTP user agent.

Gemini-Deep-Research

Seen with Gemini Deep Research

User-agent estimate, not IP-verified.

No official crawler IP list verified.

Current robots.txt behavior not independently confirmed here.

Gemini-Deep-Research

Identifier retained for reference; no current IP-verified full user agent established.

Google

Specific Google product unknown

User-agent estimate, not IP-verified.

No official crawler IP list verified.

Current robots.txt behavior not independently confirmed here.

Google

Identifier retained for reference; no current IP-verified full user agent established.

Google-Agent

Browses sites at users’ request

Official IP list

User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control.

Google-Agent

Published token; full-user-agent observation not refreshed.

Google-GeminiNotebook

Fetches user-supplied Gemini Notebook sources

610

Official IP list

User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control.

Former identifier: Google-NotebookLM

Bingbot

Powers Bing search and AI answers

16,800

Official IP list

User-agent: bingbot Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; bingbot/2.0; +http://www.bing.com/bingbot.htm) Chrome/116.0.1938.76 Safari/537.36

Applebot

Search indexing; possible model training

7,700

Official IP list

User-agent: Applebot Disallow: /private-folder/

Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.4 Safari/605.1.15 (Applebot/0.1; +http://www.apple.com/go/applebot)

Applebot-Extended

Controls training on Applebot data

Not applicable

No independent requests or IP list.

User-agent: Applebot-Extended Disallow: /private-folder/

Not applicable: robots.txt usage-control token; no separate HTTP user agent.

PerplexityBot

Indexes pages for Perplexity search

6,900

Official IP list

User-agent: PerplexityBot Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)

Perplexity-User

Fetches pages for Perplexity users

< 1

Official IP list

User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control.

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user)

Meta-ExternalAgent

Collects pages for training or indexing

5,200

User-agent estimate, not IP-verified.

No official crawler IP list verified.

User-agent: meta-externalagent Disallow: /private-folder/

meta-externalagent/1.1

Official example, not an IP-verified SEJ observation.

Meta-WebIndexer

Indexes for Meta AI search

22,300

User-agent estimate, not IP-verified.

No official crawler IP list verified.

User-agent: meta-webindexer Disallow: /private-folder/

meta-webindexer/1.1

Official example, not an IP-verified SEJ observation.

Meta-ExternalFetcher

Fetches links for users and agents

150

User-agent estimate, not IP-verified.

No official crawler IP list verified.

User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control.

meta-externalfetcher/1.1

Official example, not an IP-verified SEJ observation.

Meta-ExternalAds

Supports advertising and business tools

190

User-agent estimate, not IP-verified.

No official crawler IP list verified.

User-agent: meta-externalads Disallow: /private-folder/

meta-externalads/1.1

Official example, not an IP-verified SEJ observation.

facebookexternalhit

Creates previews for shared links

No separate daily count.

The string alone doesn’t confirm a request came from Meta.

User-agent: facebookexternalhit Disallow: /private-folder/

Meta may still fetch blocked URLs for security or integrity checks.

In my Meta AI chat test:

Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_1) AppleWebKit/601.2.4 (KHTML, like Gecko) Version/9.0.1 Safari/601.2.4 facebookexternalhit/1.1 Facebot Twitterbot/1.0

Meta’s examples for link previews:

facebookexternalhit/1.1 (+http://www.facebook.com/externalhit_uatext.php)

facebookexternalhit/1.1

Bytespider

ByteDance-linked crawler

970

User-agent estimate, not IP-verified.

No official crawler IP list verified.

Current robots.txt behavior not independently confirmed here.

Bytespider

Identifier retained for reference; no current IP-verified full user agent established.

Amazonbot

Improves services; possible model training

43,400

Official IP list

User-agent: Amazonbot Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Amazonbot/0.1; +https://developer.amazon.com/support/amazonbot) Chrome/119.0.6045.214 Safari/537.36

Amzn-SearchBot

Indexes pages for Amazon search

Official IP list

User-agent: Amzn-SearchBot Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Amzn-SearchBot/0.1) Chrome/119.0.6045.214 Safari/537.36

Amzn-User

Fetches pages for Amazon users

Official IP list

User-triggered fetches may bypass robots.txt. Do not rely on a disallow rule as an access control.

Amzn-User

DuckAssistBot

Finds sources for DuckDuckGo answers

780

Official IP list

User-agent: DuckAssistBot Disallow: /private-folder/

DuckAssistBot/1.2; (+http://duckduckgo.com/duckassistbot.html)

MistralAI-User

Fetches pages for Mistral users

Official IP list

User-agent: MistralAI-User Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; MistralAI-User/1.0; +https://docs.mistral.ai/robots)

MistralAI-Index

Indexes pages for Mistral search

< 1

Official IP list

No matching verified requests in this window.

User-agent: MistralAI-Index Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; MistralAI-Index/1.0; +https://docs.mistral.ai/robots)

Official example, not an IP-verified SEJ observation.

MistralAI-Training

Collects Mistral model training data

< 1

User-agent estimate, not IP-verified.

No official crawler IP list verified.

User-agent: MistralAI-Training Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; MistralAI-Training/1.0; +https://docs.mistral.ai/robots)

Official example, not an IP-verified SEJ observation.

ExaSearchBot

Indexes pages for Exa search

12,500

User-agent estimate, not IP-verified.

Official signed-request verification ; unavailable in these logs.

User-agent: ExaSearchBot Disallow: /private-folder/

Mozilla/5.0 (compatible; ExaSearchBot/1.0; +https://crawler.exa.ai/)

Official example, not an IP-verified SEJ observation.

Related: ExaUser (user requests), ExaSearchBot-Images (images).

Webz.io

Collects and structures web data AI systems may use

< 1

User-agent estimate, not IP-verified.

No official crawler IP list verified.

Current robots.txt behavior not independently confirmed here.

webzio

Identifier retained for reference; no current IP-verified full user agent established.

Diffbot

Feeds Diffbot search and Knowledge Graph

< 1

User-agent estimate, not IP-verified.

No official crawler IP list verified.

User-agent: Diffbot

Disallow: /private-folder/

Diffbot says its crawls honor robots.txt by default; configured or agreed exceptions can apply.

Diffbot

Published token; no current IP-verified full user agent established.

ICC-Crawler

Supports AI and multilingual research

< 1

Official IP list

User-agent: ICC-Crawler Disallow: /private-folder/

ICC-Crawler/3.0 (Mozilla-compatible; ; https://ucri.nict.go.jp/en/icccrawler.html)

CCBot

Builds open datasets reused in AI

300

Official IP list

User-agent: CCBot Disallow: /private-folder/

CCBot/2.0 (https://commoncrawl.org/faq/)

Reflectionbot

Collects pages for model development

Not measured

Official IP ranges

User-agent: Reflectionbot Disallow: /private-folder/

Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; Reflectionbot/1.0; +https://reflection.ai/bot) Chrome/151.0.0.0 Safari/537.36

Observed in SEJ logs by user-agent name, not IP-verified. At least 34,958 requests used this name from October 1 to November 29, 2026.

ElevenlabsCrawler

Collects potential ElevenLabs training data

Not measured

ElevenLabs does not list crawler IP ranges in its bot documentation.

User-agent: ElevenlabsCrawler Disallow: /private-folder/

Mozilla/5.0 (compatible; ElevenlabsCrawler/1.0; +https://elevenlabs.io/docs/bots)

Observed in SEJ logs by user-agent name, not IP-verified. At least 104,810 requests used this name from October 1 to November 29, 2026.

GrokBot-LinkPreview

Fetches links for Grok users

Not measured

Not IP-verified.

Not confirmed for this fetcher.

GrokBot-LinkPreview/1.0

We saw this string in a later Grok test.

List updated on Nov. 29, 2026. Scroll sideways to view all columns. Crawls/day is the average daily count of successful HTML downloads at SEJ.

We identified ChatGPT-User in our logs by matching requests with that user agent against OpenAI’s published IP ranges . This check matters because anyone can copy the name. For example, when a shopper asks ChatGPT to check a price, a request to your product page may appear as ChatGPT-User ; verify its IP address before attributing it to ChatGPT.

From Oct. 1 to Nov. 29, 2026, ChatGPT-User averaged about 11,100 successful HTML downloads a day at SEJ. We round larger daily averages to tens or hundreds and show < 1 for anything below one download a day, including zero.

We found Meta-ExternalAgent and ExaSearchBot in our logs, but couldn’t verify their IP addresses. We count successful downloads from these agents, but label the daily totals as user-agent estimates because anyone can use the same names.

For Reflectionbot and ElevenlabsCrawler , the “at least” figures count all requests using those names, including requests for other files and failed requests. They’re minimum totals for the full reporting period, not daily download rates.

Tip: A firewall rule that blocks every request named ChatGPT-User would turn away genuine price checks, too. To ease server load without shutting out those shoppers, look at the URLs your verified crawlers keep requesting. If many are obsolete product listings, retire those pages instead. On large sites, this can also reduce wasted crawling by Googlebot, giving it more time for products you still sell.

To estimate the load those listings put on your server, count every crawler request to their URLs, not just successful downloads.

- For example, if an article on your site averages 50 to 100 AI crawler requests a month, that’s 600 to 1,200 requests a year for one URL .

- If each of 100,000 obsolete product pages on an ecommerce site drew requests at that rate, the total would be 5 million to 10 million a month, or 60 million to 120 million a year.

### Which Bots Crawl SEJ, And Which Platforms Send Readers?

ChatGPT had the highest visitor-to-request ratio: 0.58% , compared with 0.09% for Perplexity and 0.04% for Claude.

For ChatGPT, we combined ChatGPT-User fetches with OAI-SearchBot crawls. For Claude, we included Claude-User and Claude-SearchBot , but only the user fetcher made requests we could verify. For Perplexity, we counted only its search crawler, PerplexityBot .

We compared the visitors Google Analytics 4 attributed to each platform over the whole period with every request we could verify by IP, not just the successful HTML downloads in the table. GA4 can’t tie a visitor to a particular request, so these ratios aren’t click-through rates.

SEJ visitors per 100 verified requests. Recent GA4 visitor counts are preliminary. (Image by author, December 2026)

ChatGPT led the first chart, where we counted both its search crawls and requests it made on a user’s behalf. Googlebot and Bingbot crawl automatically, so we compared their requests with automatic AI crawls: search crawls for all three platforms, plus training crawls for ChatGPT and Claude.

Using verified requests over the same period, we found a visitor-to-request ratio of 23.16% for Google and 1.36% for Bing.

Chart by Search Engine Journal, November 2026. Data: Oct. 1–Nov. 29, 2026. Recent GA4 visitor counts are preliminary. (Image by author, December 2026)

That put Google’s visitor-to-request ratio at about 18 times the 1.31% for ChatGPT’s automatic crawlers.

Across the sites Ahrefs tracked , Google sent fewer visitors in October than in September. Even so, it sent those sites more visitors than all the other search engines and AI assistants in the study combined. In my view, Google Search is still the most important channel for bringing people to a website.

### How To Check What’s Crawling Your Server

Where you find your server access logs depends on your hosting service . Some hosts let you search them in the hosting dashboard. On a Linux server running Apache, a common location is /var/log/apache2/access.log . If your host doesn’t offer a log viewer, you can download the file over SFTP or ask support for a copy.

For example, we use Claude Code or Codex to analyze these logs for our internal dashboard. We send each advertiser a report showing which AI agents fetched their sponsored articles and how many times.

AI fetches per article by days. (Image by author, December 2026)

### How To Verify Legitimate Vs. Fake Bots

Fake crawlers can spoof legitimate user agents to bypass restrictions and scrape content aggressively. For example, anyone can impersonate ClaudeBot from their laptop and initiate a crawl request from the terminal. In your server log, you will see it as ClaudeBot is crawling it:

curl -A 'Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; ClaudeBot/1.0; +claudebot@anthropic.com)' https://example.com

Verification can help to save server bandwidth and prevent harvesting content illegally. The most reliable verification method you can apply is checking the request IP.

Check all IPs and scan to match if it’s one of the officially declared IPs listed above. If so, you can allow the request; otherwise, block.

Various types of firewalls can help you with this via allowlist verified IPs (which allows legitimate bot requests to pass through), and all other requests impersonating AI crawlers in their user agent strings are blocked.

For example, in WordPress, you can use the free Wordfence plugin to allowlist legitimate IPs from the official lists (as above) and add blocking custom rules as below:

Allowlist IP setting in Wordfence (Image from author, December 2026)

Block User agent setting in Wordfence (Image from author, December 2026)

The allowlist rule is superior, and it will let legitimate crawlers pass through and block any impersonation request that comes from different IPs.

However, please note that it is possible to spoof an IP address , and in that case, when bot user agents and IPs are spoofed, you won’t be able to block it.

### Conclusion: Stay In Control Of AI Crawlers For Reliable AI Visibility

When an AI crawler overloads a server, developers may block the entire provider on their own because they’re focused on keeping the server online. In doing so, they may overlook how that decision could affect the business.

For example, a firewall rule meant to stop OpenAI’s training crawler GPTBot can also block ChatGPT-User. If a shopper then asks ChatGPT to check a price on your site, ChatGPT can’t open the product page.

That could cost you sales. Shopify recorded nearly 13 times as many orders from AI referrals in Q1 2026 as in Q1 2025. Among visits that began on a product detail page that quarter, AI referrals converted at a rate nearly 50% higher than organic search referrals. Orders from AI search were worth 14% more on average than orders from organic search.

That’s why SEO and GEO experts should flag this risk to the business and work with IT to make sure executives understand the trade-offs and approve any proposed block before it goes live.

If you want to stop the training crawls but keep those shoppers, disallow GPTBot on your product pages in robots.txt and leave OAI-SearchBot and ChatGPT-User alone. Some user-triggered fetchers may not follow robots.txt. If you need to deny a particular crawler access, enforce that restriction at your server or firewall.

After you change a rule, check that OAI-SearchBot still reaches the product pages you meant to leave open. If it stops requesting pages it used to fetch, recheck robots.txt. If it still requests them but gets denied, check the server or firewall. We’ll keep this list updated as new crawlers appear, so bookmark it for your regular log checks.

Last updated: November 28, 2026.

More Resources:

- Cloudflare Report: Googlebot Tops AI Crawler Traffic

- Marketing To AI Agents Is The Future – Research Shows Why

- Agentic AI In SEO: AI Agents & Workflows For Ideation (Part 1)

Featured Image: BestForBest/Shutterstock

Category AI Search Analytics & Data Technical SEO

Read Full Bio

SEJ STAFF Vahan Petrosyan Director of Technology at Search Engine Journal

As Director of Technology at Search Engine Journal, I lead the organization’s technology strategy and technical operations. I oversee technical SEO, cybersecurity, analytics, infrastructure, website performance, and the development of AI-powered workflow automations that streamline internal processes.

## 原文链接

[Read original](https://www.searchenginejournal.com/complete-crawler-list-for-ai-user-agents-nov-2026/588766/)
