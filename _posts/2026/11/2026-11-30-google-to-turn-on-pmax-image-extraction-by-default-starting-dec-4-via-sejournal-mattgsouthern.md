---
layout: post
title: "Google To Turn On PMax Image Extraction By Default Starting Dec. 4 via @sejournal, @MattGSouthern"
date: 2026-11-30T17:30:50+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-11-30/Google To Turn On PMax Image Extraction By Default Starting Dec. 4 via @sejournal, @MattGSouthern.md"
original_url: "https://www.searchenginejournal.com/google-pmax-image-extraction-default/599475/"
author: "Matt G. Southern"
categories:
  - "News"
  - "PPC"
  - "_src_search-engine-journal"
---

# Google To Turn On PMax Image Extraction By Default Starting Dec. 4 via @sejournal, @MattGSouthern

- Source: Search Engine Journal
- Published: 2026-11-30
- URL: https://www.searchenginejournal.com/google-pmax-image-extraction-default/599475/
- Author: Matt G. Southern
- Categories: News, PPC

## RSS 摘要

Google will turn on landing page image extraction by default for new Performance Max campaigns, even when the account-level Dynamic images setting is off. The post Google To Turn On PMax Image Extraction By Default Starting Dec. 4 appeared first on Search Engine Journal .

## 原文正文

Google To Turn On PMax Image Extraction By Default Starting Dec. 4 Skip to content

Cyber sale: Half price. For life. Ends Tuesday, Dec. 1.

Get 50% off

- SEJ

- ⋅

- PPC

## Google To Turn On PMax Image Extraction By Default Starting Dec. 4

- Google will turn on image extraction by default for new Performance Max campaigns.

- The default applies even when Dynamic images is off at the account level.

- Advertisers can opt out per campaign in the interface or through the API.

New Performance Max campaigns will have landing page image extraction on by default, even when the account-level setting is off. Here's how to opt out.

Google will turn on image extraction by default for new Performance Max campaigns starting Dec. 4, even where the account-level Dynamic images setting is off, according to a Google Ads Developer Blog post .

With image extraction, Google AI scans an advertiser’s landing pages for high-resolution images to enrich creative assets and expand reach across Search, YouTube, Display, Discover, Gmail and Maps, the post says.

Google published the post Oct. 21. The default applies across Google Ads interfaces, including the API, the Google Ads web interface and Google Ads Editor, and existing Performance Max campaigns keep their current settings.

### What Changes On Dec. 4

Until Dec. 4, a newly created Performance Max campaign with no specific image extraction setting will follow the account’s Dynamic images setting. If the account has Dynamic images turned off, then these campaigns will not pull images.

Starting Dec. 4, all new Performance Max campaigns will have image extraction enabled. According to Google’s post regarding this change, the new campaign-level default “applies even if Dynamic Image Extensions are disabled at the account level.”

That includes accounts that never had the account-level Dynamic images option on. As Google’s May 2025 post on landing page images arriving in Performance Max ads explains, the advertiser must manually opt in to turn the account-level Dynamic images on, which is done via the Google Ads interface. Google’s dynamic image assets help page still describes that setting as an opt-in.

As of Nov. 30, Google’s two help pages on Performance Max landing page images and the API’s asset automation settings page tie the default for new campaigns to the account’s Dynamic images setting, the rule until Dec. 4, and don’t mention the change.

### How To Opt Out

Advertisers who want image extraction don’t need to change anything, the post says. Those who don’t want it on new campaigns will need to opt out in each one.

Google’s landing page images opt-out page describes this option as a Landing page images check box, found within the Images section of the Campaign settings area when you create a campaign. For an existing campaign, the option is in the Images section of the Settings for your campaign under the Asset optimization menu.

In the example below, the Landing page images control is in the middle column under Image.

Screenshot of Reva Minkoff’s LinkedIn post .

Google’s developer post says that to opt out through API integration, developers should update their campaign creation requests before Dec. 4 to include the GENERATE_IMAGE_EXTRACTION option set to OPTED_OUT . To make changes to an existing campaign, developers can use an update request to modify the repeated field called asset_automation_settings . This action will replace all asset automation settings for the campaign and therefore requires developers to send every other asset automation setting they want to keep, like TEXT_ASSET_AUTOMATION , in addition to those being modified.

To identify which Performance Max campaigns follow the account-level setting, Google has provided a query using Google Ads Query Language that will list out asset automation settings for each Performance Max campaign. Any campaign that has been identified via this query with no GENERATE_IMAGE_EXTRACTION entry is currently using the account-level setting.

### Landing Page Image Rights

Google’s opt-out help page says that opting in to landing page images means “you’re confirming that you own all legal rights to the images” on the landing page, along with permission to share them with Google for advertising or other commercial use.

Google’s developer post also recommends confirming you have the rights or permissions to the images on your landing pages.

Google says the images it selects or creates from a landing page go through automated and manual quality checks before they can serve.

### Why This Matters

For accounts with Dynamic images off, the account setting stops controlling image extraction on new Performance Max campaigns from Dec. 4, so keeping extraction off takes an opt-out in each new campaign.

Teams can add the opt-out to the creation request for a campaign using an API integration before Dec. 4; teams who are creating a campaign directly through the user interface can also turn off Landing page images when they create the campaign. The audit query from Google’s post will show which existing campaigns are currently following the account-wide setting, and you can verify whether you have permission to use the images that appear on each of the landing pages your new campaigns direct users to.

### Looking Ahead

The new default takes effect Dec. 4 and applies only to campaigns created from then on. Google’s post directs questions about the change to its Google Advertising and Measurement Community server on Discord.

Featured Image: Alex Photo Stock/Shutterstock

Category News PPC

Read Full Bio

SEJ STAFF Matt G. Southern Senior News Writer at Search Engine Journal

Follow on YouTube. Matt G. Southern is the Senior News Writer at Search Engine Journal, where he’s covered Google, SEO, ...

## 原文链接

[Read original](https://www.searchenginejournal.com/google-pmax-image-extraction-default/599475/)
