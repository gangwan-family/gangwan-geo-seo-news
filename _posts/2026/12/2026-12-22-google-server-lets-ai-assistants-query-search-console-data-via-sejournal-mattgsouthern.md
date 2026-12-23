---
layout: post
title: "Google Server Lets AI Assistants Query Search Console Data via @sejournal, @MattGSouthern"
date: 2026-12-22T21:09:52+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-22/Google Server Lets AI Assistants Query Search Console Data via @sejournal, @MattGSouthern.md"
original_url: "https://www.searchenginejournal.com/google-server-lets-ai-assistants-query-search-console-data/602670/"
author: "Matt G. Southern"
categories:
  - "AI Search"
  - "News"
  - "_src_search-engine-journal"
---

# Google Server Lets AI Assistants Query Search Console Data via @sejournal, @MattGSouthern

- Source: Search Engine Journal
- Published: 2026-12-22
- URL: https://www.searchenginejournal.com/google-server-lets-ai-assistants-query-search-console-data/602670/
- Author: Matt G. Southern
- Categories: AI Search, News

## RSS 摘要

Google runs a Search Console MCP server that lets AI assistants query performance data. It isn't on Google's list of supported MCP servers. The post Google Server Lets AI Assistants Query Search Console Data appeared first on Search Engine Journal .

## 原文正文

Google Server Lets AI Assistants Query Search Console Data Skip to content

Get The Practical Guide To Google Ads Automation

Read The Article

- SEJ

- ⋅

- AI Search

## Google Server Lets AI Assistants Query Search Console Data

- Google runs an MCP server that connects AI assistants to Search Console performance data.

- Its two tools are marked read-only, with a setting for generative AI data.

- The server isn't on Google's supported list, and its tool list has changed since October.

Google runs a Search Console MCP server that lets AI assistants query performance data. It isn't on Google's list of supported MCP servers.

Via a Search Console MCP server run by Google, AI assistants can obtain the number of clicks and other metrics for your site, including those from Google’s AI features.

MCP (Model Context Protocol) is a common standard used to allow AI assistants to interface with applications and sources of information. The relevant Google server is at searchconsole.googleapis.com/mcp . On Dec. 22, I could find no reference to the server in the pages I checked describing the Search Console API, nor in Google’s list of supported MCP servers .

Jérôme Salomon of Oncrawl wrote on LinkedIn on Dec. 22 that he had his properties and performance data within minutes of connecting, AI feature clicks and impressions included. He credited Christian Amling, founder of 1ClickNinja, with finding the server. Amling posted his test results in German earlier that day.

### What The Server Can Do

On Dec. 22, two tools marked read-only were returned when I pinged Google’s server while not logged into any account.

As their descriptions say, sites_list gives a list of sites available to the given account in Search Console, and query gets clicks, impressions, CTR and average position.

Query can be filtered by scope . GENERATIVE_AI is labeled “Performance in generative AI features only.”

A new generative AI scope ( generativeAi ) was added to the Search Console API on Dec. 9, as I reported . Google’s post that day says this returns data relating to various AI features, including AI Overviews and AI Mode. Average position and query-level data are not included. As Amling wrote, the server’s AI results are available per day and per URL; requesting AI data by search query returns an error.

The server has no tools to inspect URLs, list sitemaps or check index status.

### Connecting To It

An appropriate Google access token is required to pull data, as both Salomon and Amling wrote. Following Salomon’s instructions, you can get one from the OAuth Playground by requesting read-only Search Console access, and it will be valid for around an hour.

A developer’s Oct. 25 GitHub pull request for an app that connects to the server says installing it asks for your own Google OAuth client ID and secret.

### What Google Has Said

In a Dec. 10, 2025 post , Google wrote, “We are incrementally releasing MCP support for all our services,” and started with a group that didn’t include Search Console. Its list of supported MCP servers, last updated Dec. 17, doesn’t include a Search Console server either.

### The Tool List Has Changed

The server was responding on Oct. 25. The pull request from that date describes three tools, sites_list , query and one called get . A Dec. 8 record in an API directory also lists those three tools. On Dec. 22, the server listed two.

### Why This Matters

Google’s server, on Google’s own domain, provides AI assistants with access to Search Console data. It has a setting for the generative AI data that reached the API on Dec. 9. Teams have found other ways to access Search Console data, such as third-party connectors, their own API scripts or exports to CSV files.

The server isn’t on Google’s list of supported servers, and its tool list has changed since October. Amling’s advice was to try the server without building processes for clients on it yet.

### Looking Ahead

I found no Google statement on whether the Search Console server is meant for public use or will get more tools. Salomon’s wish list starts with URL inspection.

Featured Image: agustin.photo/Shutterstock

Category News AI Search

Read Full Bio

SEJ STAFF Matt G. Southern Senior News Writer at Search Engine Journal

Matt G. Southern is the Senior News Writer at Search Engine Journal, where he has covered Google, SEO, and AI for over 13 years.

## 原文链接

[Read original](https://www.searchenginejournal.com/google-server-lets-ai-assistants-query-search-console-data/602670/)
