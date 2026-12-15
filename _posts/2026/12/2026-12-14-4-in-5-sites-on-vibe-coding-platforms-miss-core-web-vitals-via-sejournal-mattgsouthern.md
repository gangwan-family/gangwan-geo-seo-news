---
layout: post
title: "4 In 5 Sites On Vibe-Coding Platforms Miss Core Web Vitals via @sejournal, @MattGSouthern"
date: 2026-12-14T19:06:27+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-14/4 In 5 Sites On Vibe-Coding Platforms Miss Core Web Vitals via @sejournal, @MattGSouthern.md"
original_url: "https://www.searchenginejournal.com/vibe-coding-platforms-core-web-vitals/601593/"
author: "Matt G. Southern"
categories:
  - "News"
  - "Technical SEO"
  - "_src_search-engine-journal"
---

# 4 In 5 Sites On Vibe-Coding Platforms Miss Core Web Vitals via @sejournal, @MattGSouthern

- Source: Search Engine Journal
- Published: 2026-12-14
- URL: https://www.searchenginejournal.com/vibe-coding-platforms-core-web-vitals/601593/
- Author: Matt G. Southern
- Categories: News, Technical SEO

## RSS 摘要

Vibe-coding platform sites passed Core Web Vitals far less often than similarly popular sites in Android field data. The post 4 In 5 Sites On Vibe-Coding Platforms Miss Core Web Vitals appeared first on Search Engine Journal .

## 原文正文

4 In 5 Sites On Vibe-Coding Platforms Miss Core Web Vitals Skip to content

Webinar: Plan Your 2027 Local SEO With AI Visibility Signals

Save Your Spot

- SEJ

- ⋅

- Technical SEO

## 4 In 5 Sites On Vibe-Coding Platforms Miss Core Web Vitals

- Vibe-coding platform sites passed Android Core Web Vitals far less often than similarly popular sites.

- The analysis found over half of platform sites build pages in the browser with JavaScript.

- Platform sites sharing three build choices loaded faster on average than the comparison sites.

Vibe-coding platform sites passed Core Web Vitals far less often than similarly popular sites in Android field data. Three build choices set faster ones apart.

Less than 20% of websites created using AI vibe-coding systems met all three Core Web Vitals thresholds, compared to around 50% of other websites with broadly comparable levels of traffic, according to Google Chrome engineer Annie Sullivan. Both figures are based on Chrome User Experience Report (CrUX) data on real users’ experience of Chrome on Android.

Sullivan gave a talk at performance.now() in Amsterdam in November, and the video was published on YouTube on Dec. 11. She looked at six systems: Lovable, Base44, Manus, v0 from Vercel, Bolt and Replit. All CrUX figures relate to September 2026.

A subset of sites built with these systems that shared three features loaded more quickly on average than the group of other websites.

### Results From CrUX

There were 51,863 sites from these systems with relevant CrUX data available on Android, and she selected 50,500 other sites with similar amounts of traffic. Of the vibe-coded sites, 18.8% met all three “good” thresholds, compared to 52.1% of the other sites.

Android Core Web Vitals results for vibe-coding platform sites and sites of similar popularity, from Annie Sullivan’s slides.

Mean Largest Contentful Paint (LCP), using each site’s 75th-percentile value, was 3,697 ms, compared to 2,415 ms for the other sites. Google’s “good” threshold is 2,500 ms.

Mean Interaction to Next Paint (INP) was 228 ms, compared to 149 ms. The “good” threshold is 200 ms.

Of all the vibe-coded sites, 73% used React, Tailwind CSS and shadcn/ui or Radix UI together. Of sites outside these systems using this combination, 30.0% met all three thresholds. She said there may be non-AI-generated sites in that group.

### Most Vibe-Coded Sites Are Client Rendered

Over half, 52.3%, were client rendered, that is, delivered an almost empty HTML document and constructed the whole page client-side, compared to 15.0% of the other sites. Most of the rest rendered each page on the server on demand, and around 4% of both groups delivered static, pre-rendered pages.

As covered in my May post about the Google podcast on this topic, John Mueller commented that if you simply ask an AI to build you a site, it “will pick one” of a number of sensible options. On these six systems, most sites were client rendered.

Rendering setups on vibe-coding platform sites and sites of similar popularity, from Sullivan’s slides.

Server-rendered vibe-coded sites fared no better, with mean LCP 3,792 ms compared to 3,713 ms for client-rendered sites. Static vibe-coded sites had mean LCP 2,502 ms.

She went on to question whether many of these sites needed to be built as apps. Her calculation was that you would need about 80% of page views to be soft navigations, or in-app page changes, to offset the additional time to load the initial page. Chrome is currently experimenting with recording soft navigations in CrUX . With other Chrome data from Android phones, she estimated that only 1.9% of vibe-coded sites achieved that level. Using Gemini to categorize the types of sites, she found 89% of the sites suitable for delivery as static or normal multi-page HTML.

### 933 Sites Loaded More Quickly Than The Comparison Set

Starting with all 52,172 sites for which she had data on the method of rendering, she filtered to leave only the 2,185 static sites. Next, any hero image had to appear directly in the HTML, not lazy loaded, and total JavaScript on the home page had to be less than 300 KB.

If the largest single element on a static site was an image, mean LCP was 2,375 ms when it appeared in the HTML and wasn’t lazy loaded, compared to 3,085 ms when lazy loaded or injected via JavaScript. However, 74% of these static sites had text as the largest element, so this made little difference to the overall mean.

With the further filter on the amount of JavaScript, 933 sites were left, with mean LCP 2,317 ms, better than the comparison group mean of 2,415 ms.

Sullivan’s step-by-step narrowing of vibe-coding platform sites to the 933 using all three practices, from her slides.

These are averages over sets of sites, so they say nothing about the effect of making any particular change to an individual site. She stressed that she didn’t wish to be prescriptive, because Core Web Vitals let site owners see how well their sites performed without telling them what to do.

### Method

Sullivan’s analysis combines data from CrUX for September with the corresponding crawl from the HTTP Archive in October, giving details of how each site was built. The great majority of the more than 90,000 sites found, recognizable from characteristics of the generated code, were on their own domain rather than subdomains provided by the relevant system. The comparison set was selected to have broadly similar amounts of traffic, and sites with insufficient traffic don’t appear in CrUX.

### Why This Matters

In September, the majority of sites generated by these systems with sufficient traffic to appear in CrUX fell short of at least one “good” threshold on Android. These are figures from CrUX, which also supplies the data in Search Console’s Core Web Vitals report .

It is possible to achieve fast load times for sites built with these systems, as the 933 sites show. Adopting the common features of these faster sites is up to whoever sets the generator’s defaults or edits the site’s code.

Core Web Vitals “are used by our ranking systems,” according to Google’s page experience documentation . Good performance in Core Web Vitals tools doesn’t ensure high rankings. For a site with sufficient traffic, its own CrUX figures appear in Search Console and in PageSpeed Insights.

### Looking Ahead

Sullivan’s final slide read, “Today’s defaults aren’t inevitable,” and encouraged people to “Test what actually works in the field.” She referred to Modern Web Guidance , which I wrote about in November, as applicable to AI tools building websites, and suggested there may be opportunities for AI to identify when to build multi-page sites.

Featured Image: CalypsoArt/Shutterstock

Category News Technical SEO

Read Full Bio

SEJ STAFF Matt G. Southern Senior News Writer at Search Engine Journal

Matt G. Southern is the Senior News Writer at Search Engine Journal, where he has covered Google, SEO, and AI for over 13 years.

## 原文链接

[Read original](https://www.searchenginejournal.com/vibe-coding-platforms-core-web-vitals/601593/)
