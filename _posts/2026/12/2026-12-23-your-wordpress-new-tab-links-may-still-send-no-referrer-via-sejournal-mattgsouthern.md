---
layout: post
title: "Your WordPress New-Tab Links May Still Send No Referrer via @sejournal, @MattGSouthern"
date: 2026-12-23T00:30:00+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-23/Your WordPress New-Tab Links May Still Send No Referrer via @sejournal, @MattGSouthern.md"
original_url: "https://www.searchenginejournal.com/your-wordpress-new-tab-links-may-still-send-no-referrer/602700/"
author: "Matt G. Southern"
categories:
  - "News"
  - "WordPress"
  - "_src_search-engine-journal"
---

# Your WordPress New-Tab Links May Still Send No Referrer via @sejournal, @MattGSouthern

- Source: Search Engine Journal
- Published: 2026-12-23
- URL: https://www.searchenginejournal.com/your-wordpress-new-tab-links-may-still-send-no-referrer/602700/
- Author: Matt G. Southern
- Categories: News, WordPress

## RSS 摘要

WordPress 7.1 stopped the block editor from adding noreferrer to new-tab links, except in File blocks. Google's Mueller says noopener alone is probably fine. The post Your WordPress New-Tab Links May Still Send No Referrer appeared first on Search Engine Journal .

## 原文正文

Your WordPress New-Tab Links May Still Send No Referrer Skip to content

Get The Practical Guide To Google Ads Automation

Read The Article

- SEJ

- ⋅

- WordPress

## Your WordPress New-Tab Links May Still Send No Referrer

- WordPress 7.1 stopped the block editor from adding noreferrer to new-tab links, except in File blocks.

- Google's John Mueller says noopener alone is probably fine for security.

- The editor bundled with versions before 7.1 still adds noreferrer to new-tab links.

WordPress 7.1 stopped the block editor from adding noreferrer to new-tab links, except in File blocks. Google's Mueller says noopener alone is probably fine.

Until version 7.1, released on Aug. 19, the WordPress block editor added rel="noreferrer" to links set to open in a new tab. WordPress core had removed the same behavior more than five years earlier. The File block continues to add rel="noreferrer" to such links.

As Google’s John Mueller explained on the Dec. 18 Search Off the Record podcast , noreferrer prevents the destination website from knowing the referring URL. He didn’t mention WordPress, or any CMS. On Dec. 22, I wrote about his direct traffic comments from that podcast.

### What Mueller Said

The podcast covered a number of reasons why a referrer may be absent, some unrelated to Google Search. Many sites add rel="noopener noreferrer" to outbound links, Mueller said , because they believe it is a necessary security measure. If noreferrer is specified there will be no referrer passed on.

He said omitting noreferrer, and adding rel="noopener" only, was “probably fine” security-wise, and would let the destination site know where the traffic was coming from.

### What WordPress Changed, And When

WordPress core stopped adding noreferrer in version 5.6, released Dec. 8, 2020. With noopener supported in all major browsers, the commit message said, “it should now be safe to remove the noreferrer attribute from core.”

A tester on the ticket for that change reported the block editor in 5.6 was still adding the attribute to new links with a target attribute set. The ticket was closed as fixed for core, with a pointer to an issue in Gutenberg , the project that builds the block editor. The issue asked for the editor to stop adding noreferrer to links that open in a new tab.

The WordPress link editor puts “Open in new tab” under Advanced. Screenshot from WordPress.org .

A pull request for that issue, opened in November 2020, was merged April 15, 2026. It reached WordPress in version 7.1, through a sync of Gutenberg 23.1 . The 7.1 release post doesn’t mention the change.

### What The Fix Doesn’t Reach

The change ships in WordPress 7.1 and later, and in the Gutenberg plugin from version 23.1. WordPress.org’s stats showed about 30% of WordPress sites on a version before 7.1 as of Dec. 22.

The File block was left out, and its fix, a separate pull request merged in November 2026, isn’t in WordPress 7.2, the current release.

The File block has its own “Open in new tab” setting for the file link. Screenshot from WordPress.org .

In the original pull request author’s November 2020 test on a few basic blocks, existing links kept noreferrer and new links didn’t, though he said the change needed much more testing.

Wikimedia Foundation engineer Timo Tijhof on May 31 asked WordPress to backport the fix to existing stable releases. He said many apps, including Gmail and Slack, set their links to open in a new tab. When the links are copied and pasted, that setting is carried over into the WordPress editor.

### Why This Matters

In versions of WordPress before 7.1, the block editor included with the software still adds noreferrer to links set to open in a new tab. Clicking such a link results in no referrer being sent to the destination site. This is one way referrals fail to be recorded. In May 2025 I wrote about Google’s AI Mode adding noreferrer to outbound links. Traffic sent to other sites via those links appeared as direct traffic, until Google changed the code.

Crawling a site’s published pages will identify instances of noreferrer, which can be removed if the destination is a partner, sponsor or affiliate that should see the referral. Of course, if no referrer information is desired, the attribute can be left in place.

### Looking Ahead

As of Dec. 22 no decision had been made whether to backport the change to earlier versions of WordPress, or to which release or releases it would be applied if approved. Tijhof intends to publish an essay , currently in draft form, making the case that after 2016 various platforms and websites stopped sending referrers, and so “the open web slowly erased itself from the perspective of referral data.”

Featured Image: FotoField/Shutterstock

Category News WordPress

Read Full Bio

SEJ STAFF Matt G. Southern Senior News Writer at Search Engine Journal

Matt G. Southern is the Senior News Writer at Search Engine Journal, where he has covered Google, SEO, and AI for over 13 years.

## 原文链接

[Read original](https://www.searchenginejournal.com/your-wordpress-new-tab-links-may-still-send-no-referrer/602700/)
