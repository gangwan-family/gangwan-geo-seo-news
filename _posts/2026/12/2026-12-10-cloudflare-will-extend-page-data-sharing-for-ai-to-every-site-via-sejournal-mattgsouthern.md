---
layout: post
title: "Cloudflare Will Extend Page Data Sharing For AI To Every Site via @sejournal, @MattGSouthern"
date: 2026-12-10T16:00:01+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-10/Cloudflare Will Extend Page Data Sharing For AI To Every Site via @sejournal, @MattGSouthern.md"
original_url: "https://www.searchenginejournal.com/cloudflare-will-extend-page-data-sharing-for-ai-to-every-site/601028/"
author: "Matt G. Southern"
categories:
  - "AI Search"
  - "News"
  - "_src_search-engine-journal"
---

# Cloudflare Will Extend Page Data Sharing For AI To Every Site via @sejournal, @MattGSouthern

- Source: Search Engine Journal
- Published: 2026-12-10
- URL: https://www.searchenginejournal.com/cloudflare-will-extend-page-data-sharing-for-ai-to-every-site/601028/
- Author: Matt G. Southern
- Categories: AI Search, News

## RSS 摘要

Cloudflare will share customers' page data with participating search and AI services by default. Here's what's shared, what isn't and how to turn it off. The post Cloudflare Will Extend Page Data Sharing For AI To Every Site appeared first on Search Engine Journal .

## 原文正文

Cloudflare Will Extend Page Data Sharing For AI To Every Site Skip to content

Webinar: AI agents do buyer research. Get your SEO strategy ready for 2027.

Save Your Seat

- SEJ

- ⋅

- AI Search

## Cloudflare Will Extend Page Data Sharing For AI To Every Site

- Cloudflare will share data about customers' pages with participating search and AI services by default.

- The data covers page addresses, status and changes, not page content.

- Pages crawlers rarely find could reach AI services without any work from the site.

Cloudflare will share customers' page data with participating search and AI services by default. Here's what's shared, what isn't and how to turn it off.

Cloudflare is going to enable sharing of information regarding its customers’ pages with participating search and AI services by default starting Jan. 15, 2027 for existing sites on all plans, while new sites are already included, says a Cloudflare blog post .

The option, named Share site and page insights, controls sharing of information like whether a page has been modified and which page URLs Cloudflare sees being served. It does not cover page contents and can be disabled for each domain.

The move extends a pilot I covered in October to the rest of Cloudflare’s network. In that pilot, OpenAI used insights from sites that made up about 1% of Cloudflare’s network to discover and index hundreds of millions of web pages it hadn’t seen before, the post says.

### What Cloudflare Will Share

Cloudflare’s insights describe pages rather than passing along what’s on them. To build them, the company requests pages and processes their content, including running a page’s JavaScript where needed, according to its docs page for the setting .

Page-level information is for pages which are seen by Cloudflare in a sample of requests. It contains the URL of the page without query string, estimated number of requests and HTTP status codes returned, and if there is sufficient data, the country and device type of the requests. The pages can be tagged with labels like login, checkout or RSS feed. For a sample of pages, the information will also contain a hash of the content, word and number counts and whether the content changed across time ranges from one hour to 30 days.

Domain-level information contains the total number of requests, the percentage of scored requests which are considered likely automated, security and content categories and the registration date of the domain. Insights are currently released in batches, each summarizing 24 hours.

According to the post, Cloudflare does not release the contents of the pages, such as images, files and text, or any information regarding individual visitors, such as cookies, IP addresses and accounts. Traffic information is released only as aggregates.

Cloudflare also does not report URLs which appear to be personal, like password reset or unsubscribe URLs, but according to the docs this is done on a best effort basis, so not every such URL will be filtered.

### How It Works With Robots.txt And Crawler Rules

Cloudflare’s sharing of insights does not affect access to the site from crawlers. The WAF rules and bot management, including AI Crawl Control, are still in place, and according to the docs no service can use insights to bypass robots.txt.

The services that receive the insights are those whose crawlers adhere to Cloudflare’s responsible AI bot principles . The post and the docs do not mention which services will be receiving the insights. OpenAI is mentioned in the post only as the pilot partner.

Cloudflare plans to introduce a verifier soon to check whether pages it has seen can be fetched and whether they’ve changed. The company is designing it to visit only sites that share insights and to fetch pages Cloudflare already knows about instead of following links.

The docs mention that the user agent for the verifier is Cloudflare-Verifier , that it is not a web crawler, and that it will not respect wildcard disallows in robots.txt if sharing is enabled. If the verifier is blocked via robots.txt using its user agent or via a WAF rule, then the page or site will not show up in insights.

### How To Turn It Off

Cloudflare’s Share site and page insights option is available in the dashboard, on the Overview page of the Agent Readiness section. This option covers all recipients and insights. The docs also have information about API and Terraform options.

The sharing switch is on in this screenshot from Cloudflare’s announcement .

All sites which have been added to Cloudflare since Dec. 8 are opted in from the time of signup, and pilot sites have been sharing insights. According to the post, disabling the option before Jan. 15 for other sites will result in no sharing.

Turning it off later stops new sharing, but insights already sent aren’t recalled, according to the docs. The switch doesn’t block any crawler, either.

### Why This Matters

For sites on Cloudflare, participating search and AI services could discover pages that crawlers rarely find through links, without any extra effort from the site. Cloudflare’s examples include an independent bookshop’s events calendar and a local pool’s weekly timetable. Some sites may also see more crawling at first, as pages that had never been found get indexed, according to the post.

Cloudflare’s documentation says that just because a service knows about a page does not mean it will be crawled, indexed, ranked or cited, and sampling can miss pages with little activity.

Non-pilot sites added before Dec. 8 have until Jan. 15 to disable this feature before rollout, and according to the docs, pages which are blocked from Cloudflare-Verifier via a WAF or robots.txt rule won’t show up in the data.

### Looking Ahead

On Jan. 15, Cloudflare will begin providing information about non-pilot sites added before Dec. 8, but the post doesn’t mention when the verifier will be available beyond calling it “soon.”

According to the post, Cloudflare will also look into whether insights reduce redundant crawler requests and will report back on its findings. In November more than 30% of named crawler requests Cloudflare saw were redundant.

Featured Image: Visuals6x/Shutterstock

Category News AI Search

Read Full Bio

SEJ STAFF Matt G. Southern Senior News Writer at Search Engine Journal

Matt G. Southern is the Senior News Writer at Search Engine Journal, where he has covered Google, SEO, and AI for over 13 years.

## 原文链接

[Read original](https://www.searchenginejournal.com/cloudflare-will-extend-page-data-sharing-for-ai-to-every-site/601028/)
