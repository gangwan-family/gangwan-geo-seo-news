---
layout: post
title: "Google Search Console API adds AI performance data"
date: 2026-12-11T15:10:00+00:00
source: "Semrush Blog"
source_slug: "semrush-blog"
generated_from: "GEO-SEO News/Semrush Blog/2026-12-11/Google Search Console API adds AI performance data.md"
original_url: "https://www.semrush.com/blog/search-console-api-ai-performance-data/"
author: "Cecilia Meis"
categories:
  - "Industry News"
  - "_src_semrush-blog"
---

# Google Search Console API adds AI performance data

- Source: Semrush Blog
- Published: 2026-12-11
- URL: https://www.semrush.com/blog/search-console-api-ai-performance-data/
- Author: Cecilia Meis
- Categories: Industry News

## RSS 摘要

Search Console API now has AI data back to May 18. Add it to your reports without counting clicks twice.

## 原文正文

Google Search Console API adds AI performance data

Find new opportunities across AI search and SEO.

AI search and SEO.

Try free for 7 days

Login Sign up

## Google Search Console API adds AI performance data

Author : Cecilia Meis

3 min read

December 11, 2026

Google is making it easier to measure AI search performance at scale. Marketers can now add Google's first-party AI data to existing dashboards, automate reporting, and track results over time.

On December 9, Google announced that generative AI performance data and platform properties are now supported in the Google Search Console API.

The announcement follows Google's December 1 update , which introduced clicks and click-through rates (CTR) to generative AI performance reports within GSC.

### What Google added to the Search Console API

By setting the new optional scope parameter to generativeAi in the Search Analytics API, marketers can access:

- Clicks, impressions, and CTR from generative AI features

- Performance breakdowns by page, country, device, and date

- Data from AI Overviews and AI Mode in Search, including multimodal searches, and from generative AI features in Discover

- Historical data dating back to May 18, 2026

Google also added platform properties to the API. For verified Instagram, TikTok, X, and YouTube accounts, you can now pull Search, Discover, News, and generative AI performance, and the data is included in BigQuery bulk exports. Historical data begins the day you verified each account in Search Console, and you still can't add or remove platform properties through the API.

Average position and query-level breakdowns aren't available for generative AI data. Because the new scope parameter is optional, existing API integrations keep working as before.

There's a catch for anyone adding these numbers to a dashboard. Your existing API pulls already include AI features, because the default scope returns overall performance , including results from generative AI features.

So, don't add the new AI clicks on top of your organic totals, or you'll count the same clicks twice. Report them as a share of the total instead.

### AI and social performance can now go in your dashboards

Until December 9, getting Google's AI numbers into a report meant exporting them from Search Console by hand. Now you can pull AI clicks and impressions into the dashboards used to make budget and content decisions.

Adding platform properties also reinforces the value of investing in content beyond your website. Social and video content can contribute to organic search discovery, offering marketers another way to demonstrate the impact of their content distribution efforts.

### How marketers should use the new data

The API tells you what Google showed and what got clicked. It doesn't tell you what the AI answer said about you or which questions triggered it. It can't separate AI Overviews from AI Mode either, because Google reports the two together . And it says nothing about ChatGPT or other AI platforms.

An AI impression means a link to your page showed up in an AI Overview or AI Mode. If the searcher didn't click, you can't see what the answer around that link said.

As marketers incorporate the new data into their reporting strategies, they should focus on four areas:

- Establish a performance baseline : Pull your history back to May 18 and schedule a recurring pull to track AI impressions, clicks, and CTR. Note that Google logged a data error that lowered generative AI impressions from November 9 to 11.

- Prioritize content accuracy : Find the pages with the most AI impressions and check them first for outdated prices, product details, and stats. They're the pages AI features show people most.

- Evaluate off-site search performance : Compare website and platform property data to understand how social and video content contributes to search discovery and identify opportunities for content repurposing

- Monitor cross-platform AI visibility : Track brand mentions, citations, sentiment, and competitive visibility across the AI platforms your audience uses

### Complete your AI search reporting with Semrush

Marketers can complement Google's first-party performance data with Semrush to better understand their brand's visibility across the wider AI search ecosystem.

For SEO consultants and smaller marketing teams, the Semrush AI Visibility Toolkit shows brand mentions, citations, and share of voice against competitors across ChatGPT, Gemini, Google AI Overviews, and AI Mode. It also shows the prompts you appear for, which isn’t available with GSC’s API.

Position Tracking shows your daily Google rankings and whether you appear in AI Overviews, so you can line those up against the AI clicks the API reports.

For enterprise teams, Semrush Enterprise AIO provides cross-platform brand monitoring, competitive benchmarking, and stakeholder-ready reporting at scale.

Organizations building reporting infrastructure with Google's API can use Enterprise AIO to put competitive AI visibility data next to those first-party numbers and see where to invest next.

Cecilia Meis

Cecilia is a senior editor and strategist with 12+ years of experience spanning print, digital, and SEO. She’s passionate about optimizing editorial processes, upholding quality standards, and mentoring writers to deliver brand-aligned content.

Tells Google to show you more from Semrush in AI, Search, and Discover.

### Most popular pages

#### What Is Keyword Search Volume? (& How to Check It)

Keyword search volume is the average number of monthly searches for a search term in a particular location.

Keyword Research

Rachel Handley 3 min read January 10, 2025

#### How to Use Google Keyword Planner

Google Keyword Planner is a free tool that lets you research the queries people type into Google.

Keyword Research

Rachel Handley 7 min read July 23, 2024

#### How to Get Backlinks: 10 Realistic Methods

Learn how to get backlinks by responding to media requests, creating link bait, finding broken links, & more.

Link Building

Rachel Handley 10 min read October 17, 2024

## 原文链接

[Read original](https://www.semrush.com/blog/search-console-api-ai-performance-data/)
