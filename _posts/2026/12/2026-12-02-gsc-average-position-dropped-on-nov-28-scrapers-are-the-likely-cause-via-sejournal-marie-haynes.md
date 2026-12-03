---
layout: post
title: "GSC Average Position Dropped On Nov. 28 – Scrapers Are The Likely Cause via @sejournal, @marie_haynes"
date: 2026-12-02T18:00:37+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-02/GSC Average Position Dropped On Nov. 28 – Scrapers Are The Likely Cause via @sejournal, @marie_haynes.md"
original_url: "https://www.searchenginejournal.com/gsc-average-position-dropped-on-nov-28-scrapers-are-the-likely-cause/599686/"
author: "Marie Haynes"
categories:
  - "SEO"
  - "_src_search-engine-journal"
---

# GSC Average Position Dropped On Nov. 28 – Scrapers Are The Likely Cause via @sejournal, @marie_haynes

- Source: Search Engine Journal
- Published: 2026-12-02
- URL: https://www.searchenginejournal.com/gsc-average-position-dropped-on-nov-28-scrapers-are-the-likely-cause/599686/
- Author: Marie Haynes
- Categories: SEO

## RSS 摘要

Noticed a sudden drop in Google Search Console average ranking position starting Nov. 28, with no drop in clicks? The post GSC Average Position Dropped On Nov. 28 – Scrapers Are The Likely Cause appeared first on Search Engine Journal .

## 原文正文

Investigating Odd Ranking Position Drops In GSC (Nov. 28, 2026) Skip to content

- SEJ

- ⋅

- SEO

## GSC Average Position Dropped On Nov. 28 – Scrapers Are The Likely Cause

Noticed a sudden drop in Google Search Console average ranking position starting Nov. 28, with no drop in clicks? Here is what I found when I filtered by country and device.

Have you noticed a big drop in average ranking in GSC with no corresponding change in clicks or impressions? It looks like this was yet another incident caused by scrapers, most likely rank tracking tools or AI data scrapers using overseas proxies.

Many of the sites I monitor in GSC look like this:

Image Credit: Marie Haynes

Here are a few more:

Image Credit: Marie Haynes

### What Caused The Drop?

The drop in average ranking position is almost certainly caused by automatic scraping tools.

The interesting thing is that this drop goes away if you filter to see only US data:

Image Credit: Marie Haynes

Try filtering for a country like Brazil. You’ll likely see that impressions spike while the average ranking position plummets.

Image Credit: Marie Haynes

To dig into this even further, I had my Marie’s Brain system (my knowledge base of OKF files plus Antigravity using Gemini 4 Neon) connect with GSC and investigate.

Here is what it found:

- U.S., U.K., and European rankings stayed flat across all of the sites we checked.

- The drop came from a huge mobile surge across ~40 overseas countries. Starting Nov. 28 and growing on Nov. 29, mobile impressions spiked sharply in countries like Brazil, Argentina, Pakistan, Morocco, Vietnam, Tunisia, Colombia, and India.

- The impressions were almost all for queries on positions 25 to 50+ (pages 3-8) with almost zero clicks. Those fake impressions bring the overall average down.

### Why Did It Happen?

Why was there a sudden burst of scraping from countries outside of the U.S., U.K., and Europe? I don’t think it has anything to do with the fact that it was a U.S. holiday (Thanksgiving). There’s no way that many people from outside of the U.S. suddenly started searching through to page 3 and beyond and not clicking on anything. I really do think this was related to rank tracking.

My best guess is that non-U.S. proxies are cheaper and harder for Google’s bot filters to strip out.

### Credits

This issue was first raised by a user named Juan on Bluesky:

Image Credit: Marie Haynes

Although John Mueller did not see a problem in the sites he reviewed, I clearly see this across many of the sites I monitor.

It’s nothing to worry about – more of an annoyance than anything!

More Resources:

- How Rank Trackers Say They Handle Suspect Google Results

- Analysis: Google Is Poisoning Search Results For Rank Trackers

- Why GSC Impressions Are Up But Traffic Is Falling: 4 Things To Consider First – Ask An SEO

Read Marie’s newsletter, AI News You Can Use. Subscribe now .

Featured Image: Who is Danny/Shutterstock

Category SEO

Read Full Bio

Marie Haynes Owner at Marie Haynes Consulting Inc.

I like learning about Google. I’ve been obsessively learning and sharing everything I can about how Search works since 2008.

## 原文链接

[Read original](https://www.searchenginejournal.com/gsc-average-position-dropped-on-nov-28-scrapers-are-the-likely-cause/599686/)
