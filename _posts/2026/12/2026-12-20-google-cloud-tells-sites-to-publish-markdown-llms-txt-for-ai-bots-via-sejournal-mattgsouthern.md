---
layout: post
title: "Google Cloud Tells Sites To Publish Markdown & llms.txt For AI Bots via @sejournal, @MattGSouthern"
date: 2026-12-20T13:04:43+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-20/Google Cloud Tells Sites To Publish Markdown & llms.txt For AI Bots via @sejournal, @MattGSouthern.md"
original_url: "https://www.searchenginejournal.com/google-cloud-markdown-llms-txt-ai-crawlers/602331/"
author: "Matt G. Southern"
categories:
  - "AI Search"
  - "News"
  - "_src_search-engine-journal"
---

# Google Cloud Tells Sites To Publish Markdown & llms.txt For AI Bots via @sejournal, @MattGSouthern

- Source: Search Engine Journal
- Published: 2026-12-20
- URL: https://www.searchenginejournal.com/google-cloud-markdown-llms-txt-ai-crawlers/602331/
- Author: Matt G. Southern
- Categories: AI Search, News

## RSS 摘要

Google Cloud recommends Markdown pages and llms.txt for AI crawlers, but says there's no public evidence yet Markdown changes how often AI answers cite pages. The post Google Cloud Tells Sites To Publish Markdown & llms.txt For AI Bots appeared first on Search Engine Journal .

## 原文正文

Google Cloud Tells Sites To Publish Markdown & llms.txt For AI Bots Skip to content

Get The Practical Guide To Google Ads Automation

Read The Article

- SEJ

- ⋅

- AI Search

## Google Cloud Tells Sites To Publish Markdown & llms.txt For AI Bots

- Google Cloud recommends Markdown versions of pages and an llms.txt file for AI crawlers.

- It says Googlebot should keep receiving a site's normal HTML.

- It rests the case on controlling how content is represented and bot traffic costs.

Google Cloud recommends Markdown pages and llms.txt for AI crawlers, but says there's no public evidence yet Markdown changes how often AI answers cite pages.

Google Cloud is recommending that sites publish Markdown versions of their pages and an llms.txt file so AI crawlers can read their content.

The Dec. 15 blog post also says there’s no public evidence yet that a Markdown version changes how often AI answers cite a page.

Google Search Advocate John Mueller called converting pages to Markdown “such a stupid idea” on Bluesky, as I reported in February .

### What Google Cloud Recommends

Writing for Google Cloud, Cloud CDN group product manager Vinod Muralidhar and enterprise customer engineer Mike Hansen say many AI-based web crawlers won’t execute the JavaScript required to display single-page applications.

The crawlers’ generic parsers may also fail to extract useful information such as tables, prices and specs.

The authors’ proposed solution is to provide AI crawlers with a “pre-rendered Markdown version of each page”. They base the case for it on control over how a site’s content is represented and on the cost of bot traffic.

In Google Cloud’s example, a product page weighs about 150 KB as HTML and 2 KB as Markdown before compression. Compression narrows the gap, and text-heavy pages like blog posts see a smaller reduction.

Chart by Google Cloud .

They draw an analogy between publishing llms.txt and providing a sitemap.xml file to help conventional search engine crawlers index a website.

There’s little adoption yet or public evidence of a benefit from an llms.txt file, they say, but it’s very cheap to publish. And some sites are beginning to provide such “content maps” for machines, “and you should too.”

As a minimum, the authors recommend hand-crafting an llms.txt file. Sites with large numbers of pages, significant use of JavaScript, or detectable levels of AI crawler activity should build the full setup, they say.

### How It Separates AI Crawlers From People

The post lists three signals used to determine if Markdown should be returned: User-Agent, published IP ranges of known LLM providers, and Accept: text/markdown . Few crawlers currently send that header.

Markdown may be available under a different URL, for example /page.md, and these URLs would be included in llms.txt. Alternatively, it may be served from the same URL as the normal page content, so even those AI crawlers unaware of any Markdown variant get it. The post says this latter option “reaches more crawlers today.”

With Cloudflare’s Markdown for Agents product, the content is transformed to Markdown only if requested, that is, if the client sends Accept: text/markdown .

The Markdown should be equivalent to the content presented to a human visitor. This, the authors say, sets it apart from cloaking.

The AI Content Optimizer, linked from the post, can be used to implement the setup, and is available as a Terraform module to deploy on Google Cloud using Cloud Storage, Service Extensions and Cloud CDN.

### Why This Matters

According to the post from Google Cloud, sites should continue to return standard HTML to Googlebot and other traditional search crawlers. Google’s AI-based features, such as AI Overviews, use data from the standard Googlebot crawl.

As outlined in Google Search’s advice on optimizing for AI , Search does not consume Markdown or other AI-specific formats, even when producing generative results. So having llms.txt files on your site for other services will “neither harm nor help” you on Google Search.

In the same February piece, I also reported on John Mueller questioning a developer’s plan, posted on Reddit, to identify AI crawlers via user agent and return Markdown to them. This is much like what is described in the Google Cloud post.

Mueller went on to say in May that providing Markdown versions of pages may be beneficial to AI coding tools that read your site’s developer docs. However, he said: “For non-developer sites, I don’t think this makes much sense, even with more agentic traffic in the future (and if you check your logs, you’re not getting a lot of that at the moment).”

In a Reddit thread Roger Montti covered in August , Mueller said the only crawlers on his test sites that “claim to accept markdown” are SEO tools.

### Looking Ahead

In the first item on the list at the end of the post, the Google Cloud authors suggest fetching a key page using the User-Agent string of a known AI crawler, and inspecting the response. For many sites with a lot of JS, this will return almost nothing.

Mueller also suggested, in the thread from August, that you log the Accept headers and look for crawlers that say they accept Markdown.

Featured Image: Sammby/Shutterstock

Category News AI Search

Read Full Bio

SEJ STAFF Matt G. Southern Senior News Writer at Search Engine Journal

Matt G. Southern is the Senior News Writer at Search Engine Journal, where he has covered Google, SEO, and AI for over 13 years.

## 原文链接

[Read original](https://www.searchenginejournal.com/google-cloud-markdown-llms-txt-ai-crawlers/602331/)
