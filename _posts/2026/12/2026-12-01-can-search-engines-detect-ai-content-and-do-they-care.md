---
layout: post
title: "Can search engines detect AI content? (And do they care?)"
date: 2026-12-01T11:20:00+00:00
source: "Semrush Blog"
source_slug: "semrush-blog"
generated_from: "GEO-SEO News/Semrush Blog/2026-12-01/Can search engines detect AI content (And do they care ).md"
original_url: "https://www.semrush.com/blog/can-search-engines-detect-ai-content/"
author: "Vlado Pavlik"
categories:
  - "AI"
  - "_src_semrush-blog"
---

# Can search engines detect AI content? (And do they care?)

- Source: Semrush Blog
- Published: 2026-12-01
- URL: https://www.semrush.com/blog/can-search-engines-detect-ai-content/
- Author: Vlado Pavlik
- Categories: AI

## RSS 摘要

Can search engines detect AI content? Pages that read as AI-written held just 10% of No. 1 spots in our study.

## 原文正文

Can search engines detect AI content? (And do they care?)

Find new opportunities across AI search and SEO.

AI search and SEO.

Try free for 7 days

Login Sign up

Outperform your search competitors. Search now spans Google, ChatGPT, and beyond—and Semrush gives you the SEO and AI visibility tools to stay visible everywhere:

See how AI platforms talk about you

Discover valuable topics to cover

Get AI-powered strategy suggestions

Build keyword plans with personalized insights

Identify fixes to improve technical health

Benchmark yourself against competitors

Try for Free

10M marketing professionals have already used Semrush

## Can search engines detect AI content? (And do they care?)

Author : Vlado Pavlik

15 min read

December 1, 2026

Contributor: Faizan Ali

If AI drafts or rewrites any of the content you publish, those pages may already carry a watermark you can’t see. So can search engines detect AI content?

Gemini and Claude watermark the text they generate, and now OpenAI does the same for ChatGPT users in the European Union (EU) and for API customers who opt in.

If search engines can read those watermarks, the bigger worry is what they do next. Will Google and Bing rank AI-assisted pages lower, or penalize them outright?

Below, we’ll explain how AI content detection works, which watermarks search engines could read, how Google and Bing treat AI content, and where AI use creates search engine optimization (SEO) risk.

### Can search engines detect AI content?

Search engines can detect some AI content, but every method that works on page text returns a probability rather than proof. And neither Google nor Bing treats AI-generated content on its own as a reason to rank a page lower or penalize it.

That answer covers two separate questions. The first is technical: Can a search engine tell that a page was written with AI? The second is about policy: If it can, does it treat that page differently? Much of the worry about watermarks comes from treating these as the same question.

On the technical side, Google already has the means to detect some AI content. It has watermarked text from its Gemini app and web experience since 2024 , so it holds the key to check that text. Bing hasn’t said it checks pages for AI-generated text at all.

### How AI content detection works

AI content detection works through three methods. Search engines also have a fourth way to judge content, search quality signals, which doesn't detect AI at all. Each method answers a different question, and only search quality signals are known to play a role in how search engines rank pages.

Method

What it tells you

What it can’t prove

Who can run it

AI classifiers (e.g., GPTZero)

The text has patterns common in AI-written text

Who wrote it, or which model was used

Anyone with a detection tool

Watermarks (e.g., SynthID Text, textGrain)

The text carries a hidden signal from a specific provider’s model

How much a person wrote or edited, or that unmarked text is human-written

Only the provider that holds the key, plus organizations it grants access

Provenance metadata (e.g., Content Credentials)

A file’s embedded label says AI created or edited it

Anything about text on a page (labels attached to files can be removed)

Anyone with a compatible verification tool

Search quality signals (e.g., near-duplicate or templated pages)

The content looks low-value, repetitive, or mass-produced

Whether AI or a person produced it

Search engines

#### AI classifiers

AI classifiers estimate whether text was AI-written by scoring patterns such as how predictable its word choices are. That means they can flag text that reads like AI, but they can’t prove who wrote it or which model was used.

Tools like GPTZero learn the habits that tend to separate AI-generated text from human writing, such as repetitive sentence structures and stock phrases. Anthropic gives two examples of these tells: AI models often reach for the “this isn’t [X], it’s [Y]” construction, and they use “quietly” more often than you’d expect.

Those patterns aren’t unique to AI, so classifiers make mistakes in both directions:

- Missed AI text: Heavy editing can make an AI draft pass as human

- False positives: Formulaic human writing, like templated product descriptions, can read as AI-generated

So, treat a classifier score as a signal about how text reads. That signal still matters: in our study , pages classified as AI-generated made up 10% of position 1 results and about 17% to 19% of results at positions 4 through 10. That makes a detector a useful last check before publishing. If it flags a draft, don't just reword it until the score drops. Add what the page is missing, using the checklist later in this article.

#### AI watermarks

An AI watermark is a statistical pattern an AI model builds into its word choices as it writes. Only those with that model’s detection key can check for it.

When several words would fit a sentence equally well, a watermarked model uses a secret key, instead of an ordinary random number, to settle which one it picks. The text reads the same and contains no hidden characters, according to Anthropic . But across a long enough passage, those choices form a pattern that a detector with the key can recognize.

Three major providers now watermark at least some of the text their models generate, but they use two methods. The Claude watermark is a version of Google’s SynthID Text, the same method Gemini uses. Only ChatGPT’s textGrain is separate. Here’s how they compare as of December 2026:

Gemini

Claude

ChatGPT

Method

SynthID Text

A version of SynthID Text

textGrain

Text watermarking since

May 14, 2024 , more than two years before the EU AI Act’s marking rules took effect

Models launched on or after August 2, 2026 , when EU rules took effect, plus some older models

Announced October 5, 2026 , in response to the EU AI Act; EU rollout over the following weeks

Where it applies

Gemini app and web

All Claude products, worldwide

Eligible ChatGPT and Codex text in the European Union (EU), rolling out, plus opt-in for API customers worldwide

Who can check text

Google, which holds the key. Its public SynthID Detector , opened to everyone in October 2026, checks images, video, and audio, not text

Organizations in Anthropic’s private preview, such as regulators, media, fact-checkers, and researchers

Approved researchers and expert organizations

Images and files

SynthID watermark, checkable in SynthID Detector, the Gemini app, Chrome, and Google Search, including Lens, AI Mode, and Circle to Search

Content Credentials, with a public checker

Content Credentials and SynthID, with a public verification tool

Watermarks have three main limits:

- They only exist in the words the model chose. A watermark can’t show how much a person added or edited. When Claude only proofreads your writing, Anthropic says there may be too little for the mark to register.

- They’re weaker in short passages and where fewer word choices are interchangeable , like math, code, or facts with only one right answer . On psychology questions, OpenAI’s detector caught its watermark in about 80% of 200-token passages (roughly 150 words) and about 95% at 400 tokens (roughly 300 words).

- Each key only detects its own provider’s watermark. So unmarked text isn’t proof of human authorship. It could come from another model, or from before that provider started watermarking.

#### Provenance metadata

Provenance metadata is a signed label attached to a file that records whether AI created or edited it. It matters for images and video, but rarely for the text on your pages.

Most of these labels, called Content Credentials, follow a standard from the Coalition for Content Provenance and Authenticity (C2PA). Both Claude and OpenAI attach them to supported image files, andboth offer a public tool to check them.

Because the label lives in the file’s metadata, it can be stripped. And text copied from an AI tool into a content management system (CMS) never carries one.

For SEO, provenance metadata mostly applies to the AI-generated images you publish. If you sell through Google Merchant Center, Google requires AI-generated product images to carry the IPTC DigitalSourceType metadata tag set to TrainedAlgorithmicMedia.

#### Search quality signals

Search quality signals judge what content delivers, whoever or whatever wrote it. That’s why search engines don’t need to identify the model behind a page to rank it lower.

Instead of looking for an AI fingerprint, search engines can evaluate patterns across a page or site, such as:

- Hundreds of near-duplicate pages

- One template repeated with only the keyword swapped

- Thin answers that don’t resolve the query

- Factual errors

- No sign of editorial review

Google says its systems, including SpamBrain, analyze patterns and signals to identify spam.

Google’s Search Quality Rater Guidelines ask human raters to search for the same patterns. Section 4.6.5 tells raters to give a site the lowest rating when they “ strongly suspect scaled content abuse ,” even if they can’t tell whether generative AI was involved. Google’s September 2025 update to the guidelines expanded their definition of generative AI.

Rater scores don’t directly influence rankings , but Google uses them to evaluate its ranking systems. So they indicate what those systems aim to catch.

This approach applies to low-value content from any AI tool, including text with no watermark, and from human writers too. For a search engine, that’s more useful than proving which model wrote a particular paragraph.

### Can Google detect AI content from ChatGPT, Claude, or Gemini?

Google can detect watermarked text from Gemini because it holds the SynthID key, but it can’t read Claude’s or ChatGPT’s watermarks without access from Anthropic or OpenAI. Google also hasn’t said that Google Search checks text watermarks when ranking pages.

As the table above shows, Anthropic and OpenAI both limit detector access to approved organizations. Both companies plan to expand access over time, but neither has said whether search engines qualify.

In search, Google uses SynthID to help people check images. Since May 2026, searchers can check whether an image was made with AI by asking Google Lens, AI Mode , or Circle to Search. Google presents these checks as a tool for searchers and hasn't said it uses them in ranking. They also don't work on text.

### Does Google penalize AI content?

Google doesn’t penalize content for being AI-generated, but in our study of 42,000 blog pages , pages classified as AI-generated made up 10% of position 1 results, compared with about 17% to 19% at positions 4 through 10.

Google’s position has been consistent since 2023. Its guidance on AI-generated content says appropriate use of AI or automation isn’t against its guidelines, while using it to generate content primarily to manipulate rankings breaks its spam policies. Google also says it has handled poor-quality content from both humans and automation for years, so the same standard applies to both.

Its current guidance also describes generative AI as useful for researching a topic and adding structure to original content.

So, does Google rank AI content? Yes, but Google says that “using AI doesn’t give content any special gains.” Google judges it the same way as any other page: on whether it’s useful and original. Our study shows how pages classified as human-written and AI-generated are spread across Google’s top 10 results. In November 2025, before Claude and ChatGPT started watermarking text, we took the top 10 Google results for 20,000 keywords, kept the blog pages, and ran each one through GPTZero, an AI classifier. At position 1, 80.5% of results were classified as human-written, 10% as AI-generated, and 9.5% as mixed.

The AI-generated share stays between 10% and 12% for the top three positions, then jumps to about 17% at position 4 and holds between 17% and 19% through position 10. That helps explain another finding from the same study: 72% of SEOs who use AI content said it ranks at least as well as human-written content. If you judge AI content by whether it reaches page one, it looks like it's doing fine. The difference only shows up in the top three spots.

Keep in mind what these numbers measure. GPTZero judged only the finished text, so the study shows how top-ranking pages read rather than how they were made. A heavily edited AI draft can be classified as human-written. And the data shows a correlation between how pages read and where they rank. It doesn’t show a rule Google applies. What it does suggest is that pages that read like generic AI output are less likely to hold position 1, whoever produced them.

### Does Bing penalize AI content?

Bing doesn’t penalize content just for being AI-generated, either. Its guidelines now target large volumes of content published without oversight or editorial review, a narrower focus than before.

The previous version of its guidelines described content generated by an automated process without human involvement as malicious and said it would result in penalties. In February 2026, Bing rewrote that section. The current guidelines now say:

“Large-scale content generated without oversight, quality control, or editorial review often lacks usefulness, accuracy, and originality, and may be excluded from indexing.”

Bing still lists this among the practices it treats as abuse, and the consequences go past rankings. Its guidelines now cover Bing search, Copilot, and grounding API results, which supply pages as sources for AI answers. Not following them can lead to reduced visibility in Bing search, reduced eligibility for grounding, or removal from the Bing index.

Bing’s policy also reaches beyond Bing itself. DuckDuckGo says most of the web links and images in its results come from Bing.

So for Bing, what matters is whether someone reviewed the content and made sure it's useful and accurate before publishing it at scale.

### What do search engines care about?

Search engines care whether content is accurate, original, and created to help people. Google’s and Bing’s guidelines judge AI-assisted content on those qualities, not on the tool that drafted it.

- Accuracy: Google tells publishers to manually fact-check and review all AI-generated content before publishing, because generative AI outputs “may contain inaccuracies (also known as hallucinations).” Bing’s guidelines add that you should update content when facts change and remove outdated information, so incorrect details don’t surface in its results.

- Originality and effort: Google’s rater guidelines (section 4.6.6) reserve the lowest rating for pages where nearly all the main content is copied, rewritten, or AI-generated without meaningful effort or originality. Bing similarly asks for content that’s original, authoritative, and fully satisfies user intent. So a page that only repeats existing content is at risk.

- People-first purpose: Google’s ranking systems aim to reward people-first content , created mainly to help readers. Bing says the same, and extends it to AI answers: content should be created for users, and not to manipulate rankings or trigger citations in AI responses. Google added the same idea to its spam policies in May 2026, defining spam to include "attempting to manipulate generative AI responses in Google Search."

- Experience and expertise: Google looks for content that shows qualities of Experience, Expertise, Authoritativeness, and Trustworthiness (E-E-A-T) , and Bing lists authority and trust signals among what supports visibility in both its search results and Copilot. This is where human input matters most, since first-hand experience has to come from someone who has it.

- Context for readers: Google suggests adding AI disclosures where readers might wonder how a page was created, and accurate bylines where they’d ask who wrote it. Google also discourages listing AI as the author , and its helpful content guidance frames all of this as the “Who, How, and Why” behind your content.

### Why scaled content abuse is the real SEO risk

Scaled content abuse is the real SEO risk because AI makes low-value pages cheap to publish at volume, and Google’s spam policies target that pattern.

Google’s spam policies describe scaled content abuse as publishing a large number of pages mainly to game search rankings instead of serving readers. The policy covers unoriginal content that adds little to no value, “no matter how it’s created.” It lists using generative AI tools to produce many pages without adding value as one example.

Using AI alone doesn't violate the policy. Publishing many low-value pages to game rankings does, and people can do that without AI. But AI removes the cost that used to limit how many pages a team could publish.

Google says sites that violate its spam policies may rank lower or disappear from results entirely. It finds violations through automated systems and, when needed, human review that can lead to a manual action. Recovery is slow, too. After a site fixes the issues, Google says the site’s rankings may improve only once Google’s systems learn , over a period of months, that the site complies.

Google is also improving these systems often. It ran four spam updates in 2026 : in March, June, August, and September. The September update rolled out over about two weeks. Google didn’t say which practices these updates targeted, but each one was an improvement to the automated systems that enforce its spam policies.

Bing applies the same logic, and its guidelines add a cost that can hit before any penalty. Bing decides how much of a site to crawl based partly on its signal quality and crawl value. So a large volume of low-value or duplicate URLs can delay indexing of your important pages and make them less likely to be used as sources in Copilot and other AI answers.

How much risk AI adds depends on how it fits into your workflow:

- Human draft, AI polish: Each page starts from a person’s knowledge, and AI only tightens the wording. This is the lowest-risk pattern.

- AI draft, heavy human editing with original input: The same quality standards apply as for any page. The question is whether the finished page adds something readers can’t get from what already ranks.

- AI draft, quick human pass, nothing new added: A single page like this may not break any policy, but it gives search engines no reason to prefer it over the pages it was drawn from. Publish enough of them, and they start to match what the scaled content abuse policy describes.

- Unedited AI output published at volume: This is the highest-risk pattern. The risk grows with every page you add, because spam systems and raters judge patterns across a whole site.

To check whether your site already shows signs of this pattern, run Semrush’s Site Audit , open the Issues tab, and search for “duplicate.” The “pages have duplicate content issues” error flags pages whose content is 85% identical, and related checks flag duplicate title tags and meta descriptions, a common sign of templated pages.

### Can AI content be made undetectable?

AI content can be made harder to detect through heavy editing, but undetectable content isn’t the same as content worth ranking. So optimize for what the page adds.

Editing does weaken watermarks, and the providers say so themselves. In a separate OpenAI test on 400-token passages, swapping one word in 10 for a synonym cut watermark detection from about 92% (with no edits) to 66%. Swapping one in four cut it to 17%. Anthropic says light edits probably won't remove Claude's watermark completely, but rewriting every word removes it. At that point, Anthropic notes, it’s arguable whether the text still counts as AI-generated.

Rewording a page to get past a detector doesn't add anything to it. Bing’s guidelines make the same point about rewritten content: lightly rewriting existing content without new insight or perspective counts as scraping.

A better standard is that AI can support your SEO content workflow , but the finished page should contain something AI couldn’t have produced without your data, expertise, research, experience, or point of view.

Before you publish an AI-assisted page, check that it includes at least one of these:

- Your own data : Numbers from your customers, product, or campaigns that no one else has

- A result you tested : What happened when you tried the tactic, tool, or approach yourself

- Expert input : A quote or insight from someone with first-hand experience of the topic

- Your own process : Screenshots or steps from how your team does the work

- A decision and the reason behind it : Where you landed on a trade-off, and why

### Make your AI-assisted content worth ranking in search

More AI text now carries a watermark, and Google ran four spam updates between March and September 2026. Neither changes what search engines reward. A watermark only tells a provider that its model was involved. It says nothing about whether a page deserves to rank.

The question that matters for your team is whether each page gives search engines a reason to prefer it over everything else on the topic. Run every AI-assisted page through the checklist above before it goes live.

Pages that pass that check also look more like the pages AI platforms cite. In our study of more than 300,000 URLs cited by ChatGPT Search, Google AI Mode, and Perplexity, E-E-A-T signals had the second-strongest link to getting cited, after clarity and summarization.

To track how visible your brand is in AI answers for the topics you cover, use Semrush’s AI Visibility Toolkit . For the bigger picture, see our guides on how AI affects SEO and earning visibility in AI Search .

Vlado Pavlik

Vlado is a content marketer with 10+ years of experience in SEO, content strategy, and website building. As Content Operations Lead at Semrush, he focuses on improving content workflows, optimizing processes, and helping scale content production.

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

[Read original](https://www.semrush.com/blog/can-search-engines-detect-ai-content/)
