---
layout: post
title: "Half Of Self-Hosted WordPress Sites Run 7.2. Some Turn Off /random/ via @sejournal, @MattGSouthern"
date: 2026-12-23T21:34:31+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-23/Half Of Self-Hosted WordPress Sites Run 7.2. Some Turn Off random via @sejournal, @MattGSouthern.md"
original_url: "https://www.searchenginejournal.com/wordpress-7-2-adoption-random-post-redirect/602654/"
author: "Matt G. Southern"
categories:
  - "News"
  - "WordPress"
  - "_src_search-engine-journal"
---

# Half Of Self-Hosted WordPress Sites Run 7.2. Some Turn Off /random/ via @sejournal, @MattGSouthern

- Source: Search Engine Journal
- Published: 2026-12-23
- URL: https://www.searchenginejournal.com/wordpress-7-2-adoption-random-post-redirect/602654/
- Author: Matt G. Southern
- Categories: News, WordPress

## RSS 摘要

WordPress 7.2 is on about half of self-hosted WordPress sites, and some people who manage client sites are turning off its default-on random post redirect. The post Half Of Self-Hosted WordPress Sites Run 7.2. Some Turn Off /random/ appeared first on Search Engine Journal .

## 原文正文

Half Of Self-Hosted WordPress Sites Run 7.2. Some Turn Off /random/ Skip to content

Paid Media In 2027: The Agency Playbook + 5 Ad Platform Checklists

Get The Playbook

- SEJ

- ⋅

- WordPress

## Half Of Self-Hosted WordPress Sites Run 7.2. Some Turn Off /random/

- WordPress 7.2 is already on about half of self-hosted WordPress sites.

- Some people who manage client sites are switching off 7.2's default-on random post address.

- Until it's turned off, /random/ can bring up posts marked noindex.

WordPress 7.2 is on about half of self-hosted WordPress sites, and some people who manage client sites are turning off its default-on random post redirect.

WordPress 7.2 is on about half of self-hosted WordPress sites two weeks after its release, according to WordPress.org , and some people who manage client sites are already switching off its new /random/ address.

That address (example.com/random/, for instance) sends visitors to a random published post, and it can bring up posts marked noindex. It’s on by default, and WordPress has no setting to turn it off. Several plugins do, including one from Aaron Jorbin, who wrote WordPress’s announcement of the feature .

### Reactions To The Random Redirect

Simon Harper posted about /random/ the morning after the release, saying he’s “ turning it off on all client websites .” He also made a free plugin that does the job.

Freelance engineer Jorijn Schrijvershof, who maintains WordPress sites for businesses, asked whether /random/ is a security risk . His answer is no, but he’s concerned it could cause excess server load because the redirect can’t be cached, and a bot could hit it over and over. It’s “a nice touch” for a blog with a big archive, he said. “On a business site or web shop I turn it off.”

“Fun idea! Not sure it should be ON for every site though,” said Brad Williams , co-owner of the WebDevStudios agency.

In November, before the feature was released, Yoast SEO creator Joost de Valk objected to it being on by default. The items in his Dec. 17 list of what WordPress needs include an “ easy way to disable features you don’t need, no random nonsense .”

### How To Turn It Off Without Code

Jorbin’s plugin, God Does Not Play Dice , went live on WordPress.org on Dec. 11. From its settings screen, site owners can restrict what posts /random/ will pull from, or disable the redirects altogether. Admin and Site Enhancements , a plugin with over 200,000 active installs, has also added an option to turn them off.

There is still no setting to turn off /random/ from within WordPress itself. In a comment under his announcement post on Nov. 4, Jorbin said that “opt-out options are not added for every feature, otherwise the options pages would become unusable.”

In my November preview of 7.2 , I said that turning off /random/ would require coding. But at that time, two plugins that turn it off, No Random Posts and Disable Random Content , had already been released.

With redirects limited to selected archives, /random/ returned a 404 on the demo site. Screenshot from Disable Random Content , December 2026.

### How The Updates Have Gone

WordPress.org had 7.2 at 50.26% of versions in use on Tuesday morning. On release day, WordPress co-founder Matt Mullenweg wrote that he saw automatic updates pass 1 million with a 99.67% success rate.

WordPress versions in use on Dec. 22, 2026. Screenshot from WordPress.org .

Andrew Hoyer, a developer who manages client sites, tested 7.2 ahead of time and said three days after the release that “ every upgrade this week happened without a single problem .”

Remkus de Vries, a WordPress performance specialist, got an error uploading images to one of his sites. WordPress 7.2 can resize images in the browser and upload the smaller versions separately, and Cloudflare’s firewall was challenging those requests. He fixed it with an exception in Cloudflare .

### Icons, MCP & The Missing Secrets API

The new dashboard icons received mostly positive feedback when web designer Aleks Simov asked on X whether people thought they were better or worse.

WordPress 7.1 on the left and 7.2 on the right. Screenshot of Aleks Simov’s post on X , December 2026.

Fernando Tellado, a WordPress consultant in Spain who has added /random/ controls to his own plugins, summed up 7.2 in Spanish as nice icons nobody asked for, a /random/ feature everyone will want to turn off, and a new theme. He’d rather have had built-in support for Model Context Protocol (MCP), which connects AI tools to a site. He also wanted the Secrets API, a way for plugins to store credentials, which was pulled from 7.2 in November. MCP is on de Valk’s list too.

### Why This Matters

On a client site that’s been updated to 7.2, the random redirect is on unless someone has turned it off. By default, it picks from published posts that aren’t password-protected, however old.

Setting a post to noindex is no guarantee the redirect skips it. According to a Yoast GitHub issue , WordPress “ignores the Yoast SEO noindex setting” when picking a post. Depending on what plugins are installed, more or fewer posts may be fair game . So anyone noindexing posts will probably want to check if /random/ brings them up. The four plugins named above allow someone running a website to disable the redirect, no developer required.

### Looking Ahead

On Nov. 6 Yoast opened its GitHub issue to determine what Yoast SEO should do regarding /random/. An option to disable it is among the possibilities. The issue was still open at the time of writing on Tuesday.

WordPress is seeking feedback on various aspects of the 7.2 release process through Jan. 19. Version 7.3 is currently proposed for April 20 .

Featured Image: Roman Samborskyi/Shutterstock

Category News WordPress

Read Full Bio

SEJ STAFF Matt G. Southern Senior News Writer at Search Engine Journal

Matt G. Southern is the Senior News Writer at Search Engine Journal, where he has covered Google, SEO, and AI for over 13 years.

## 原文链接

[Read original](https://www.searchenginejournal.com/wordpress-7-2-adoption-random-post-redirect/602654/)
