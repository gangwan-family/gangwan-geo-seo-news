---
layout: post
title: "Google’s UK AI Click Tag Travels With Shared Links via @sejournal, @MattGSouthern"
date: 2026-12-04T02:57:41+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-04/Google’s UK AI Click Tag Travels With Shared Links via @sejournal, @MattGSouthern.md"
original_url: "https://www.searchenginejournal.com/google-uk-ai-click-tag-shared-links/600178/"
author: "Matt G. Southern"
categories:
  - "AI Search"
  - "News"
  - "_src_search-engine-journal"
---

# Google’s UK AI Click Tag Travels With Shared Links via @sejournal, @MattGSouthern

- Source: Search Engine Journal
- Published: 2026-12-04
- URL: https://www.searchenginejournal.com/google-uk-ai-click-tag-shared-links/600178/
- Author: Matt G. Southern
- Categories: AI Search, News

## RSS 摘要

A URL parameter marks UK clicks from AI Overviews and AI Mode, but shared links carry it too, so analytics segments need a referrer check. The post Google’s UK AI Click Tag Travels With Shared Links appeared first on Search Engine Journal .

## 原文正文

Google's UK AI Click Tag Travels With Shared Links Skip to content

Guide: AI Max Drove 68% Of Retail Invalid Clicks

Get The AI Max Findings

- SEJ

- ⋅

- AI Search

## Google’s UK AI Click Tag Travels With Shared Links

- Google now tags UK clicks from its AI search features with a URL parameter.

- Shared links carry the tag, so some tagged visits can come from social posts.

- Check referrers, redirects and cache rules before reporting on tagged visits.

A URL parameter marks UK clicks from AI Overviews and AI Mode, but shared links carry it too, so analytics segments need a referrer check.

Links with Google’s new UK AI click tag are already being shared on X, so you might encounter the tag even when a visit doesn’t come from an AI search result.

On Dec. 1, Google added a section to its guide to spotting Search traffic in analytics , saying it adds googsrc=ai-uk to the URL when users in the United Kingdom click a link in AI Overviews, AI Mode or generative AI features in Discover. The tag lets a site’s analytics pick out those visits. When I wrote about the page in November , the guide didn’t cover AI Mode or AI Overviews.

SEO consultant Gerry White posted on X on Dec. 2 that he could see the parameter on “hundreds of URLs now, across a range of clients” while checking Cloudflare. He wrote that it is “breaking cache in Cloudflare at the moment” and asked how Google Analytics handles it.

### What Google Added

Google’s AI click tag is used only on organic links. According to the guide, the click tag isn’t added to links from Google Ads and has no impact on crawling, indexing and ranking of pages. When a URL contains query parameters, the tag is appended to the end of the existing query string.

The guide’s recommended way to set up tracking for tagged visits is to add a filter, segment or custom dimension in your analytics tool that looks at the landing page URL for googsrc with a value of ai-uk.

Look in your server logs for this parameter within the requested URL. The guide also says it’s important to be aware of whether your analytics configuration or redirects are removing the parameter, so that it’s still available when the page view is logged.

Since all three features share one value, it will not be possible to use the tag to separate out visits based on whether they came from AI Overviews, AI Mode or generative AI features in Discover.

According to the document, these tagged visits represent “only part” of a site’s traffic from Search generative AI features since the parameter is only applied for UK users. If you want to see the “full traffic” from Search generative AI features, the document points you to the generative AI performance report in Search Console. That report started showing clicks from AI features such as AI Overviews and AI Mode on Dec. 1, which I covered that day .

### Shared Links Carry The Tag

A search for googsrc=ai-uk on X.com on Dec. 3 showed people posting links to news stories whose URLs included the parameter. When someone clicked on one of these links, it would take them directly to the article with the parameter attached, even if they were outside the United Kingdom.

For example, this Dec. 3 post on X links to a Discover Wildlife article. Opening the link from the post leaves googsrc=ai-uk in the address bar.

Screenshots of X and Discover Wildlife, December 2026.

Any analytics segment that includes tagged visits based solely on the URL of the landing page will pick up those shared-link visits as well. Tagged visits arriving with X.com or another outside site as their referrer came via a shared link. Tagged visits without a referrer are difficult to categorize since, according to the guide, browser or privacy settings can cause a blank referrer field on Search referrals.

### Cloudflare’s Default Cache Key

Cloudflare’s default cache key includes the full URL with query string. The default setup has the tagged URL as one cache key and the plain URL as another. A website can select which query string parameters will be included in the cache key via Cloudflare’s cache rules.

### Today’s UK Deadline

The Competition and Markets Authority (CMA) gave Google until Dec. 3 to conform to its requirements for how Google treats publishers in the United Kingdom. Those requirements let publishers stop Google from using their content in its UK AI search features. Google has three additional months to implement a page-level control on the use of publisher content.

As of Dec. 3, the Google traffic guide does not reference the CMA or explain why the tag is only added for users in the UK.

### Why This Matters

A googsrc=ai-uk segment lets you see how visitors from tagged links interact with your site, which you can’t do from click data alone in Search Console. Before creating reports from this segment, check the referring site for each tagged session, remove sessions that came from social media or other external sites, and confirm that your redirects and your CDN are preserving the URL parameter.

### Looking Ahead

Google only adds the AI click tag for users in the UK. The documentation changelog, where the Dec. 1 update is listed, is the place to look for any changes to the countries where the tag is added. Sites with UK traffic can begin gathering tagged visits now and filter them by referrer as they come in.

Featured Image: Tetiana Yurchenko/Shutterstock

Category News AI Search

Read Full Bio

SEJ STAFF Matt G. Southern Senior News Writer at Search Engine Journal

Follow on YouTube. Matt G. Southern is the Senior News Writer at Search Engine Journal, where he’s covered Google, SEO, and AI for over 13 years.

## 原文链接

[Read original](https://www.searchenginejournal.com/google-uk-ai-click-tag-shared-links/600178/)
