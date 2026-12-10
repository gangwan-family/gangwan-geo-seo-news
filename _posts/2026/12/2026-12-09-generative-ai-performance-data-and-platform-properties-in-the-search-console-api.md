---
layout: post
title: "Generative AI performance data and platform properties in the Search Console API"
date: 2026-12-09T00:00:00+00:00
source: "Google Search Central Blog"
source_slug: "google-search-central-blog"
generated_from: "GEO-SEO News/Google Search Central Blog/2026-12-09/Generative AI performance data and platform properties in the Search Console API.md"
original_url: "https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms"
categories:
  - "_src_google-search-central-blog"
---

# Generative AI performance data and platform properties in the Search Console API

- Source: Google Search Central Blog
- Published: 2026-12-09
- URL: https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms

## RSS 摘要

Today, we're bringing generative AI performance data and platform properties to the Search Console API. Following last week's Search Console reporting updates, this release brings two of the most requested capabilities from the Search ecosystem into the API so developers, SEOs, and creators can work with this data programmatically.

## 原文正文

Generative AI performance data and platform properties in the Search Console API | Google Search Central Blog | Google for Developers Skip to main content

- Search Central

- English

- Deutsch

- Español

- Español – América Latina

- Français

- Indonesia

- Português – Brasil

- Русский

- 中文 – 简体

- 日本語

- 한국어

- Google Search Central Blog

- Home

- Search Central

- Google Search Central Blog

## Generative AI performance data and platform properties in the Search Console API

Wednesday, December 9, 2026

Today, we're bringing generative AI performance data and platform properties to the Search Console API . Following last week's Search Console reporting updates , this release brings two of the most requested capabilities from the Search ecosystem into the API so developers, SEOs, and creators can work with this data programmatically.

As Google Search evolves, we're continuing to invest in the Search Console API to make performance data more accessible and useful at scale. Whether you're building third-party tools, managing dashboard pipelines, or tracking content across websites and social channels, these additions bring new reporting capabilities directly into your existing integrations.

### Generative AI performance data in the Search Analytics API

You can now pull generative AI performance data directly from the Search Analytics API using a new optional scope parameter. Setting scope to generativeAi returns clicks, impressions, and CTR from generative AI features (such as AI Overviews and AI Mode in Search, or generative AI features in Discover) for the requested search type, matching the Search and Discover generative AI performance reports in Search Console.

Your existing API integrations will keep working without any changes. Generative AI data is available for Web text-based, Web multimodal, and Discover search types, with historical data going back to May 18, 2026. As in Search Console, average position and query-level breakdowns aren't included; supported dimensions and filters match the Search and Discover generative AI reports (see the Help Center documentation linked previously for details).

Here are three ways you can use generative AI data in the API:

- Automate generative AI reporting at scale : Pull clicks, impressions, and CTR by page, country, device, or date into your internal dashboards, or scheduled alerts without manual exports.

- Compare generative AI performance across countries and site sections : Filter or group by country and page to compare how different regional versions or content sections of your site perform in generative AI features over time.

- Track performance across text, visual, and Discover AI experiences : Combine generative AI with web, web multimodal, and discover to monitor how audiences discover your content across different Search and Discover surfaces.

#### Sample API request

For example, this request pulls clicks, impressions, and CTR for your top pages in Search generative AI features over a month:

{ "startDate" : "2026-11-01" , "endDate" : "2026-11-30" , "type" : "web" , "scope" : "generativeAi" , "dimensions" : [ "page" ], "rowLimit" : 10 }

#### Sample API response

{ "rows" : [ { "keys" : [ "https://example.com/guide" ], "clicks" : 420 , "impressions" : 12500 , "ctr" : 0.0336 }, { "keys" : [ "https://example.com/overview" ], "clicks" : 185 , "impressions" : 5000 , "ctr" : 0.037 } ], "responseAggregationType" : "byPage" }

Just like with Discover and Google News, if a property has no generative AI impressions for the requested period, the response won't include any rows.

### Platform properties in the Search Analytics and Sites API

Earlier this year, we introduced platform properties so site owners and creators can measure how their Instagram, TikTok, X, and YouTube content performs on Google Search. Starting today, platform properties are supported in Search Console APIs and will also be included in the bulk data export to BigQuery .

Platform properties work with the existing Sites API and Search Analytics API methods. To query a platform property, pass the siteUrl returned by the Sites API (which uses the sc-creator-profile: prefix) into searchanalytics.query , just like you do for a website or domain property. Starting on day one, you can pull Search, Discover, and News performance alongside the new generative AI performance data. Historical data is available from the date the platform property was verified in Search Console.

In sites.list and sites.get , each platform property entry now includes an optional platformProperty object with its platform (YouTube, Instagram, TikTok, or X) and account handle (when available). This lets tools display a recognizable name instead of an internal channel or profile ID. Website and domain entries remain unchanged. Adding and deleting properties is currently not supported in Platform properties.

Here are three ways you can use platform properties with the API:

- Discover properties and automate tracking at scale : Use sites.list to automatically find all verified website and platform properties in an account (including each platform name and handle), then schedule automated performance reporting across every property you manage.

- Combine related website and social properties in one view : When a business or creator has both a website and social channels, pull Search, Discover, and generative AI performance across those properties into a single dashboard to see their combined Search footprint.

- Run deeper content analysis in BigQuery : Enable bulk data export for platform properties in Search Console settings to export daily performance data into BigQuery and join Search metrics with your publishing calendar, content categories, or campaign data.

### Getting started and feedback

For full parameter details, supported values, and examples, check the updated Search Analytics API , Sites API , and platform properties documentation.

We hope these additions make it easier to automate your reporting and explore how audiences find your content across Google Search. If you have questions or feedback, reach out to us on LinkedIn or post in the Google Search Central Community .

Posted by Daniel Waisberg , Search Advocate

Except as otherwise noted, the content of this page is licensed under the Creative Commons Attribution 4.0 License , and code samples are licensed under the Apache 2.0 License . For details, see the Google Developers Site Policies . Java is a registered trademark of Oracle and/or its affiliates.

## 原文链接

[Read original](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms)
