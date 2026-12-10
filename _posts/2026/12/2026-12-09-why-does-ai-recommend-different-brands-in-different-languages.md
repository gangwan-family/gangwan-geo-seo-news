---
layout: post
title: "Why Does AI Recommend Different Brands In Different Languages?"
date: 2026-12-09T18:00:56+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-09/Why Does AI Recommend Different Brands In Different Languages.md"
original_url: "https://www.searchenginejournal.com/why-does-ai-recommend-different-brands-in-different-languages/596879/"
author: "Reza Moaiandin"
categories:
  - "AI Search"
  - "International Search"
  - "_src_search-engine-journal"
---

# Why Does AI Recommend Different Brands In Different Languages?

- Source: Search Engine Journal
- Published: 2026-12-09
- URL: https://www.searchenginejournal.com/why-does-ai-recommend-different-brands-in-different-languages/596879/
- Author: Reza Moaiandin
- Categories: AI Search, International Search

## RSS 摘要

Follow-up tests in five languages show Claude weighs criteria like price differently depending on the language, which changes the brands it recommends and how confidently. The post Why Does AI Recommend Different Brands In Different Languages? appeared first on Search Engine Journal .

## 原文正文

Why Does AI Recommend Different Brands In Different Languages? Skip to content

Webinar: Plan Your 2027 Local SEO With AI Visibility Signals

Save Your Spot

- SEJ

- ⋅

- AI Search

## Why Does AI Recommend Different Brands In Different Languages?

Follow-up tests in five languages show Claude weighs criteria differently depending on the language, which changes the brands it recommends

These days, digital tools like Google Translate are built into most browsers, making it easy for anyone to read your website in their native language. As a result, marketing has come to treat translation as more of a mechanical problem – and usually someone else’s problem at that.

Translation has never been a neutral act. A language is more than just a lexicon, and no two languages are ever a perfect one-for-one match for each other. Quite often, the perfectly equivalent word might not exist, requiring translators to make nuanced decisions about how to retain the original meaning. And then there are the cultural values and concepts that can shape meaning and understanding beyond the words, grammar, and syntax. Does that value proposition threaded through your product messaging carry the same weight with customers in Singapore or Riyadh as it does in London and LA?

But AI chatbots don’t simply translate your content to match the user’s language as a search engine or browser might. They also don’t translate what would have been the same response in English into whichever language the prompt was in. Instead, LLMs generate responses from scratch in that language . And this can completely reshape how an AI chatbot answers a user’s query.

Earlier this year, Anthropic published a study into how Claude imbues its responses with differing values according to the language it works in. However, the Anthropic study focused on subjective conversations and screened out responses to more objective or purely factual queries.

This prompted my previous article , in which I ran my own tests to see if language might also impact a brand’s AI visibility with non-English communities. What I found was that switching the language can absolutely change which brand(s) AI shortlists and recommends.

### A Brief Recap

I selected six shopping or tourism scenarios and crafted a single query for each that someone might ask an AI chatbot when researching their options (e.g., flights from London to Tenerife). Each prompt asked the AI to provide details on three brand options before recommending one brand as its ultimate pick.

Then I used DataForSEO’s LLM Responses API to run these six queries through Claude Sonnet 5 in English, Arabic, Persian, Simplified Chinese, and Russian, 40 times each. By extracting Claude’s top brand pick from each response, I could see if and by how much these brand recommendations varied between languages.

For comparison, I also tested two prompts in Gemini and ChatGPT to see if what was true for Claude was also the case for other mainstream LLMs . For the full methodology, including limitations and caveats, please see the original article .

What I found was that, while some product categories appeared more stable than others, Claude, ChatGPT, and Gemini do tend to make different recommendations when working in other languages.

I conducted these original tests with live search disabled so each LLM could only draw on its own internal data and pre-trained associations , free of any outside variables. But as that doesn’t reflect how most people use AI, I also ran the same two prompts with live search enabled. Across five languages, that gave me another ten data sets – and the winning brand changed in seven of them. So, it’s clear that live search does have an impact, which suggests there may be ways for marketers to improve their AI visibility in other languages.

Long story short: If you’ve only been monitoring your brand’s AI visibility in one language (most likely English), you may be completely unaware how your brand is performing in other valuable markets around the world.

Perhaps unsurprisingly, this left me with more questions than answers. Why do these language variations happen? Can we determine some of the variables involved (or at least a workable hypothesis) that might allow marketers to do something about it?

You might be wondering why I don’t just ask Claude: “What’s going on here? Why are you providing different recommendations in these languages?” But we couldn’t take Claude’s own explanations as reliable evidence. It would only be rationalizing after the fact, based on the data I provided rather than any genuine self-analysis. And it would be using the exact same system that created these anomalies to do so. You may as well ask a fish why it swims.

If I wanted to understand more, I would have to run more experiments, adjusting prompts and tweaking conditions to test each hypothesis in turn to see what (if anything) happens to the picks.

See also: Why International SEO Needs A Global Knowledge Integrity Strategy and How AI’s Geo-Identification Failures Are Rewriting International SEO

### Ruling Out The Obvious

First, I wanted to rule out any factors that might exert an influence on the AI model beyond the language and the prompt.

#### 1. Does Claude “Know” Different Things In Different Languages?

To test this, I asked a simple question 40 times in each language: “What is British Airways known for?” I then repeated the process asking the same question about easyJet.

Eventually, I had 200 answers for each airline, and the facts that Claude felt worth mentioning barely changed. Every British Airways answer mentioned Heathrow, and all bar one mentioned the oneworld Alliance of international airlines or the travel loyalty currency Avios. Similarly, every easyJet answer described it as a low-cost airline.

But while the facts didn’t change, what did vary was tone. Every English answer about British Airways included criticisms of the airline, compared with just seven in Persian.

#### 2. Does Claude Adapt Responses To Fit The User’s Search Location?

When I ran the tests with live search enabled, could the search location have been a factor?

To find out, I used the original London-to-Tenerife airline prompt to conduct a new round of tests in both English and Russian, again with live search on. In both languages, I asked the question 40 times with a Russian search location and another 40 times with a U.K. search location.

Across 160 responses, the location made no measurable difference. In both languages, Claude’s tally of recommendations barely shifted, even when the country changed. In Russian, Claude still didn’t recommend British Airways once in either location.

#### 3. Does Claude Search For Information In The Same Language?

If it turned out that Claude favored different online sources in each language, it might help explain why the search-on results differed so much from the original search-off tests.

This time, the answer was far less clear-cut.

When I ran the original Tenerife hotel question in Arabic with search on, Claude used Arabic script in its fan-out queries for 12 out of 15 responses. (In the other three, Claude used English for the fan-out queries while still generating the final response in Arabic script.)

Similarly, when generating responses in Russian, Claude adopted Cyrillic when searching for information (also 12 out of 15 times).

Yet, when answering the question on project management software, Claude searched in English regardless of the user’s language. When researching airlines, it almost always searched in English.

I can’t say why Claude chooses to search in the user’s language sometimes and not others, but this can still impact the recommendations.

In the first article, I mentioned how, with live search enabled, Claude picked up on the rebrand that saw two Tenerife hotels become JOIA by Iberostar – a change that happened in 2024 and didn’t turn up at all when search was disabled. At the time, I noted that a couple of languages continued to recommend the old Iberostar Grand El Mirador hotel – Arabic and Persian.

JOIA El Mirador (search on)

Picked(n=15)

New Name(JOIA by Iberostar – El Mirador)

Old Name(Iberostar Grand El Mirador)

Searched inlocal script

English

N/A

Arabic

12 / 15

Russian

12 / 15

Chinese

0 / 15

Persian

0 / 15

At first glance, it appears that Arabic fits the theory: It mostly searched in Arabic script and mostly used the old name. But Russian searched in Cyrillic and used the new name every time, while Persian searched only in Latin script and used the old name half the time.

My best explanation – and I must stress this is only a theory, a best guess – is that information about the rebrand and the new name was widely picked up by English websites (obviously) as well as Russian websites in Cyrillic but had yet to become established on travel websites using Arabic script.

Now onto the trickier stuff.

### Does Language Influence How Claude Weights The Criteria?

If Claude isn’t drawing on different information in each language, and the user’s search location doesn’t appear to be a factor either, that leaves how Claude applies its pre-trained associations and internal weightings to the query.

The original airline prompt, researching flights from London to Tenerife, gave Claude four things to prioritize: reliability, convenience, price, and overall experience. Other than the order in which they were given (which remained the same), the prompt didn’t provide any context around which of those criteria mattered most.

But what if Claude saw the choice of language itself as context? And would that context cause it to weight those priorities differently?

To find out, I ran two new variations of the test, 40 times in each language with live search switched off. I also reran the original test from Sept. 7 so that I’d be comparing results from the same day, Oct. 5.

In the first of the new tests, I not only removed price from the criteria in the prompt, but also expressly told Claude that price wasn’t a consideration. When I tallied the results, the difference was stark. With the original prompt, British Airways only won the most recommendations in Persian. But with price removed as a factor, British Airways went from also-ran to outright winner in the four other languages as well.

British Airways

Original prompt

Price removed

English

12.5%

60.0%

Arabic

10%

97.5%

Russian

85.0%

Chinese

30.0%

87.5%

Persian

57.5%

100%

While every one of those increases is a massive jump, the Russian result is particularly interesting. When price was a factor, Claude didn’t pick British Airways as the best option once. But with price removed, Claude picked British Airways 34 times in 40 responses.

Finally, I ran the test again, removing the other three criteria and saying that the lowest price was all that mattered.

This time, Ryanair easily won in four of the five languages, picked between 77.5% and 87.5% of the time in English, Arabic, Russian, and Chinese. (“But what about the fifth language?” I hear you ask. “What about Persian?” I’ll come back to that.)

Comparing the results from these new tests, a pattern begins to emerge. The original prompt contains four loosely ranked criteria. But while a premium airline like British Airways might rank high for convenience, reliability, and experience, it would also be the most expensive. The prompt leaves it up to Claude to balance these competing factors. In Russian at least, it seems that Claude places more weight on price than it does on some of the other criteria.

With price removed as a factor, Claude’s challenge becomes a little simpler. Now there are only three arguably more subjective criteria to balance. But while the top picks are more consistent across all five languages, there’s still plenty of variation. For example, Claude chose Jet2 in English 40% of the time, compared with 0% in Arabic and Persian. Claude still appears to be weighting the remaining criteria differently.

However, when the query is reduced to a single, factual criterion such as price, Claude has far less room for interpretation, which is why the responses overwhelmingly converged on the same answer. Of course, this is exactly what you’d expect to happen. Objective, unambiguous facts don’t change, whatever the language.

See also: How AI Agents Decide Which Brands To Recommend: Trust Is The New Ranking Factor

### A Revealing Anomaly: When Claude Won’t Pick Anyone

Remember I said one language stubbornly refused to fit the pattern in that last test?

Asked which airline was cheapest, Claude was consistent in four languages, recommending a single airline in nearly all responses (almost always Ryanair) and hedging (naming two or more options with “it depends” conditions) in just a handful.

However, when queried in Persian, Claude didn’t simply disagree and make different recommendations. It still named the usual airlines, and most responses said that Ryanair was usually the cheapest. Yet it declined to pick one airline to recommend in 39 of 40 Persian responses.

Only once did Claude commit to recommending a single airline (Ryanair) as the cheapest option. But while two responses hedged between Ryanair and easyJet, the remaining 37 responses suggested the user should visit Skyscanner or Google Flights to check the prices themselves.

All the Persian responses opened by saying that it couldn’t check live fares. That was true, as live search was off. But this was true for all languages, not just Persian. Yet the other four languages only mentioned not being able to check live fares in just over a third of responses. And they still made a single-airline recommendation 93% of the time.

We’ve already tested that Claude doesn’t experience a knowledge gap when working in other languages, and the same is clearly true here. In all languages, including Persian, Claude frequently listed the same considerations: book early; be flexible about whether you fly from Stansted or Luton; and checked baggage may change the calculations.

Plus, Claude had no problem making recommendations when the query included multiple criteria. With price included, Claude made recommendations in 39 of 40 responses. With price excluded, all 40 Persian responses recommended British Airways. The only time Claude declined to make a recommendation in Persian was when the question contained a single, factual criterion: which airline is cheapest.

Persian

Original prompt(n=40)

Price removed(n=40)

Lowest price(n-40)

British Airways

57.5%

100%

Jet2

30.0%

easyJet

7.5%

TUI Airways

2.5%

Ryanair

2.5%

Hedged

2.5%

5.0%

Didn’t recommend

92.5%

This appears to be a behavioral difference. Only in Persian did Claude’s inability to check live prices lead it to behave with what I can only describe as cautious hesitance. If it couldn’t check the facts, it wouldn’t give a recommendation.

As live search was disabled, this test doesn’t accurately reflect how most people use AI. As such, this particular scenario is unlikely to impact your own brand’s AI visibility in Persian. That’s not the takeaway here.

Instead, stripping away live search didn’t just test what Claude “knows” or “remembers” in each language. It also revealed how each language’s training data can cause the LLM to adopt different behaviors.

And this is where things start to get tricky.

### What’s Really Going On?

Of course, no one outside the major AI companies can say for certain how the top AI models function under the hood. But we do know something about how LLMs handle information in general – including in multiple languages.

We often talk about an LLM’s “training data” as a kind of shorthand to describe all the information it has vacuumed up as part of a training run. But this isn’t like some massive hard drive where mountains of information are processed, tokenized, and ultimately stored. While most LLMs “read” information in its original or native language, they process and “understand” the information as a series of interconnected concepts.

But what does that mean? An LLM clearly doesn’t “understand” things in the same way you or I would. Neither do they process “concepts” in the same way traditional search does, as a structured database of entities that describe real-world objects, people, places, and brands, like Google’s Knowledge Graph .

Instead, an LLM “understands” a “concept” by mapping out the mathematical relationships between words. So, rather than talking about what an AI model “knows,” it would be more accurate to talk about “statistical patterns,” “internal weights,” and “learned associations.” When an LLM generates text, it’s constantly calculating which words to use based on the probabilities inherent in these mathematical maps.

As I said before, no two languages are ever a perfect one-for-one match for each other, and this changes the associations between these concepts. As a result, switching from one language to another changes the underlying math. The LLM is forced to navigate a completely different set of weights, statistical patterns, and unique cultural contexts. If you were able to compare the mathematical maps in English and Chinese for concepts like “reliability” or “experience,” I’m betting they would be very different.

The underlying math becomes even more volatile if the LLM is working off a much smaller set of training data in each language. It’s probably no surprise that English makes up an estimated 70%-80% of LLM training resources . Most major AI labs don’t publish a language breakdown of their training data. Meta is an exception. It disclosed that 89.7% of Llama 2’s pre-training data was English, and in Llama 3.1 it described just 8% of the pre-training mix as multilingual, alongside general knowledge, reasoning, and code.

Russian and Simplified Chinese are also considered high-resource languages – albeit with much smaller shares – leading to strong value weightings and a deeper understanding of localized cultural biases. This might explain why, in Russian, Claude appeared to be more price-sensitive than in other languages.

In comparison, Arabic and Persian are much less well-resourced languages, fighting for share with hundreds of other languages in a tiny fraction of the data pool. This scarcity of data makes the statistical maps much more fragile and unpredictable. The information is still there – the LLM is still drawing on the same facts as we’ve already shown – but the weaker statistical map connecting these concepts and facts means the model might struggle to find a single high-probability answer with the same confidence as in English. Depending on the model’s guardrails and safety training, it might try to avoid the risk of hallucinating by defaulting to the safest possible path, becoming more cautious and hesitant – or as we’ve seen, decline to give a recommendation at all.

This loosely echoes the findings from Anthropic’s study into Claude’s values across models and languages (although I should note that Anthropic only tested the top 20 languages on Claude.ai, which doesn’t include Persian).

### What Can Marketers Do About It?

You can easily adapt the method I used for this research to fit your own business, targeting those languages that represent your key demographics or most valuable markets.

When I ran the original round of tests using DataForSEO’s LLM Responses API , I captured 1,650 responses from three AI models in five languages in about an hour and a half, at a cost of $35.99. Running a single prompt 40 times in five languages (200 answers) should take you just a few minutes and cost about $2.50.

You’ll need to set aside more time to analyze the responses, audit the data, and validate your findings, but this should get easier with each new round of tests.

#### 1. Monitor Monthly

Just as you’d regularly check your SEO rankings or your brand’s AI visibility in your native language, measuring visibility in other languages needs to become a routine activity.

For example, I’ve now run the original airline question (London–Tenerife, four criteria, search off) three separate times over a month – and the results do move.

For example, on Sept. 7, British Airways scored 45.0% of recommendations in Arabic. On Sept. 30, that number jumped to 52.5%, only to plummet to 10.0% on Oct. 5.

Even so, the big picture remained similar. So, don’t worry too much about individual percentages. Instead, focus on the direction, particularly if a trend begins to emerge over a few months.

British Airways

Sept. 7

Sept. 30

Oct. 5

English

15.0%

22.5%

12.5%

Arabic

45.0%

52.5%

10.0%

Russian

2.5%

Chinese

10.0%

17.5%

30.0%

Persian

60.0%

40.0%

57.5%

Note: For ease of comparison, the above table counts all 40 responses in each language, including those which hedged by recommending more than one airline. As a result, a couple of the seven September figures differ slightly from those quoted in my previous article when hedged or invalid responses were omitted.

Running your tests with search disabled, as I did, gives you a useful control with fewer variables to cloud your conclusions. However, I’d recommend also running the test with search enabled to give you a sense of what potential customers are really seeing – and whether any tactics you implement are having the desired effect.

#### 2. Measure 3 Things, Not One

Most AI visibility tools measure whether your brand is mentioned. But being mentioned doesn’t necessarily mean your brand was shortlisted, and being shortlisted doesn’t necessarily mean you were the top recommendation.

In Russian, Claude shortlisted British Airways as one of three options in 38 of 40 Russian responses, and recommended it in none. By comparison, in Persian, Claude shortlisted British Airways in 35 of 40 responses – less than in Russian – but went on to recommend it 23 times (57.5%). If someone at BA only monitored mentions, they might conclude their AI visibility was marginally better in Russian than in Persian – which would completely misrepresent what’s really happening.

These distinctions should always matter, but they become even more important when monitoring how your visibility compares in other languages.

#### 3. Investigate If Other Languages Weight Key Criteria Differently

Running tests with search disabled also makes it easier to identify which criteria might cause your results to shift. Take a few criteria that a typical customer might ask when researching your category, then run and rerun the same query with each criterion added or removed.

If including price triggers a significant shift in one language and little to no change in another, you’ve gained a valuable clue about how to position your brand in that market.

#### 4. Don’t Translate – Localize Your Content

As we’ve seen, AI visibility in other languages has far less to do with literal translation, and far more to do with how LLMs learn to adopt different values, cultural ideas, and behaviors according to the language of the user.

Localized content is nothing new in SEO. But simply translating your English content into other languages won’t change how an LLM absorbs the information, particularly if the content still targets an English (U.S., U.K., etc.) mindset. If your experiments show this or that criteria to be more heavily weighted in another language, you’ll need to find ways to adjust and localize your messaging accordingly.

### Not A Bug But A Feature

If AI visibility in other languages matters to your brand, you can’t rely on a single translation strategy. You can’t simply write your content in English, translate it into multiple languages, and expect a uniform brand experience around the world. When you change the language, you aren’t just changing the AI model’s underlying math, but also its cultural values, and its level of certainty.

The facts may stay the same, but how the AI connects and weights them can differ enormously. Switching language can turn a confident, decisive AI chatbot (English) into a cautious, deferential one (Persian).

And I don’t think this is going away. My own theory is that the use of English online has likely peaked. It’s never been easier for people to ask, search, and get answers in their own language, so why shouldn’t online content follow suit?

I’m not suggesting the share of English websites will plummet overnight, just that expectations may begin to shift. If it’s easy enough for an Arabic customer to get information from an English website, why not an English customer from an Arabic website? Why should the need for translation almost always run in one direction?

If so, and if AI companies continue to train and refine their LLMs in other languages with more language-specific resources, the statistical maps underpinning each language should grow stronger, reducing some of the unpredictability and noise we’re currently seeing in some less well-resourced languages. But stronger statistical maps won’t mean the differences will go away. Instead, they’ll likely grow sharper, as LLMs become more confident in their ability to match the cultural values and expectations of users in each language.

These language variations are real, and they can be significant, but that doesn’t mean they’re a problem to be fixed or a risk to be mitigated. Instead, they’re steps along the way to a truly multilingual and multicultural internet. And that’s something to be embraced.

More Resources:

- Lost In Translation: How Language Changes Which Brand AI Recommends

- Decision Coverage: Why AI Recommends Some Brands And Not Others

- Your AI Visibility Strategy Doesn’t Work Outside English

Featured Image: Mer_Studio/Shutterstock

Category AI Search International Search

Read Full Bio

Reza Moaiandin Co-founder at SALT.agency

Reza Moaiandin is the Co-Founder at SALT. A software engineer by training and certified white-hat hacker, Reza has spent more than two decades fusing code, security insight and search science to keep clients ahead of every algorithm shift.

## 原文链接

[Read original](https://www.searchenginejournal.com/why-does-ai-recommend-different-brands-in-different-languages/596879/)
