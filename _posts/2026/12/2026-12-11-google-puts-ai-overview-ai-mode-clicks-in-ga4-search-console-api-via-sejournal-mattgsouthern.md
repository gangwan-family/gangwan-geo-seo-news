---
layout: post
title: "Google Puts AI Overview & AI Mode Clicks In GA4 & Search Console API via @sejournal, @MattGSouthern"
date: 2026-12-11T08:00:31+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-11/Google Puts AI Overview & AI Mode Clicks In GA4 & Search Console API via @sejournal, @MattGSouthern.md"
original_url: "https://www.searchenginejournal.com/google-ai-overview-ai-mode-clicks-ga4-search-console-api/601140/"
author: "Matt G. Southern"
categories:
  - "AI Search"
  - "News"
  - "_src_search-engine-journal"
---

# Google Puts AI Overview & AI Mode Clicks In GA4 & Search Console API via @sejournal, @MattGSouthern

- Source: Search Engine Journal
- Published: 2026-12-11
- URL: https://www.searchenginejournal.com/google-ai-overview-ai-mode-clicks-ga4-search-console-api/601140/
- Author: Matt G. Southern
- Categories: AI Search, News

## RSS 摘要

A new Analytics report and an API update bring AI Overviews and AI Mode clicks, impressions and CTR into reporting outside Search Console. The post Google Puts AI Overview & AI Mode Clicks In GA4 & Search Console API appeared first on Search Engine Journal .

## 原文正文

Google Puts AI Overview & AI Mode Clicks In GA4 & Search Console API Skip to content

Webinar: AI agents do buyer research. Get your SEO strategy ready for 2027.

Save Your Seat

- SEJ

- ⋅

- AI Search

## Google Puts AI Overview & AI Mode Clicks In GA4 & Search Console API

- Google Analytics now has a report showing AI Overviews and AI Mode clicks by page.

- Google also added AI search data to the Search Console API.

- This puts AI search data in reports and dashboards outside Search Console.

A new Analytics report and an API update bring AI Overviews and AI Mode clicks, impressions and CTR into reporting outside Search Console.

Google Analytics now has a Generative AI report which shows impressions, clicks and click-through rate from AI Overviews and AI Mode for each page on your site (per the release notes ). The data is drawn from a linked Search Console property.

The report got there a day after Google started returning the same type of AI data via the Search Console API. Search Console itself started to show AI Overviews and AI Mode clicks and CTR on Dec 1st (as I reported that day ). The two changes meant that data was now in the tools that teams already report on for organic search.

### What The GA4 Report Shows

The help page for the report places it in GA4’s Search Console collection (alongside the Search Console reports that GA4 already had). The dimensions are page, country and device and the metrics are impressions, clicks and CTR. They’re defined in the same way as in the Search Console Generative AI performance report and the data goes back no further than 18th May 2026.

The help page states that the AI figures are shown in isolation (they’re not combined with the Analytics metrics such as active users, sessions or key events). That’s what differentiates the report from the Google Organic Search Traffic report in GA4 which lists landing pages with both Search Console and Analytics metrics.

### Getting The Report

The report comes into being once a GA4 web data stream has been linked to a Search Console property. The setup page states that creating the link requires the Editor role on the Analytics property and verified ownership of the Search Console property.

The Search Console collection starts out as unpublished and you publish it from the Library in the left hand menu. The report then appears under Reports > Search Console > Generative AI. Search Console data makes it to GA4 48 hours after Search Console has collected it.

### AI Data In The Search Console API

Google’s post of 9th December says that the Search Analytics API now takes an optional scope parameter. If set to generativeAi it will return the clicks, impressions and CTR for the various generative AI features (e.g. AI Overviews, AI Mode and Discover’s AI features).

The AI data is available for the web , webMultimodal and discover search types and it goes back to 18th May 2026. As in Search Console the AI rows have no average position and no query level breakdowns.

The post suggests pulling the data into internal dashboards or scheduled alerts “without manual exports”. In her Dec 4 SEJ walkthrough Marie Haynes had an AI tool read the report via its browser as the data wasn’t in the API at that point and some of her ‘how to’ steps had readers manually exporting CSV files from Search Console.

### Why This Matters

For agencies and analysts reporting from GA4, AI search clicks can now be included in reports for clients and managers without having to make a separate trip to Search Console.

Teams that build their own dashboards can of course pull the AI search figures through the API on a schedule (same as how they already pull other Search Console data).

### Looking Ahead

Look at the Insights report in Search Console for the AI query groups and impression share. They appear in a Generative AI features card that Google mentioned in its Dec 1 post is rolling out to a global subset of properties first. Neither the API post nor the GA4 help page refers to query groups.

The bars show impression share for each query group in Search Console Insights. Screenshot from Google Search Central .

Featured Image: ChristianLphoto/Shutterstock

Category News AI Search

Read Full Bio

SEJ STAFF Matt G. Southern Senior News Writer at Search Engine Journal

Matt G. Southern is the Senior News Writer at Search Engine Journal, where he has covered Google, SEO, and AI for over 13 years.

## 原文链接

[Read original](https://www.searchenginejournal.com/google-ai-overview-ai-mode-clicks-ga4-search-console-api/601140/)
