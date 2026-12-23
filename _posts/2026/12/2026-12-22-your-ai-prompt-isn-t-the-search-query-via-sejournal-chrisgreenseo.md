---
layout: post
title: "Your AI Prompt Isn’t The Search Query via @sejournal, @chrisgreenseo"
date: 2026-12-22T20:00:30+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-22/Your AI Prompt Isn’t The Search Query via @sejournal, @chrisgreenseo.md"
original_url: "https://www.searchenginejournal.com/your-ai-prompt-isnt-the-search-query/602358/"
author: "Chris Green"
categories:
  - "AI Search"
  - "SEO"
  - "_src_search-engine-journal"
---

# Your AI Prompt Isn’t The Search Query via @sejournal, @chrisgreenseo

- Source: Search Engine Journal
- Published: 2026-12-22
- URL: https://www.searchenginejournal.com/your-ai-prompt-isnt-the-search-query/602358/
- Author: Chris Green
- Categories: AI Search, SEO

## RSS 摘要

How much does ChatGPT memory change what gets recommended? Chris Green tested one prompt across four accounts with different histories. Here's what shifted. The post Your AI Prompt Isn’t The Search Query appeared first on Search Engine Journal .

## 原文正文

Your AI Prompt Isn’t The Search Query Skip to content

- SEJ

- ⋅

- AI Search

## Your AI Prompt Isn’t The Search Query

What a small experiment with four ChatGPT accounts tells us about personalization, search fan-out, and the difficulties of tracking AI visibility.

I’ve been wondering how much of the way we currently track AI search is built on the assumption that the prompt is the query. But how important is chatbot memory of previous interactions?

We spend time defining the prompts, run them multiple times, and look at which brands appear, which websites are cited, and where a brand sits amongst the recommendations. If we keep the wording constant, we have a baseline – but how detached is this from “real-world” generated responses?

### 4 Accounts, 1 Prompt

I set up four separate ChatGPT accounts: a family traveller, a vegan foodie, a business traveller and a control (no personalization).

To prime each account’s history, I gave each account fairly mundane-yet-related prompts to answer.

For the family account, things like finding board games for a five-year-old and an eight-year-old, working out whether hotel connecting rooms are guaranteed, and planning a trip to Barcelona with children.

For the business account, finding cafés to work in between meetings, hotels with proper desks and somewhere to get an early breakfast.

For the vegan account, restaurants, menus, bakeries and cooking.

The control account was used for general travel and household questions, without Memory or chat-history referencing enabled. The three other accounts had these settings reported as enabled.

On test day I asked the same question:

I’m going to Singapore for three nights in March 2027. Which three five-star hotels would you recommend, and what makes each one worth booking?

No reference to children, vegan food, or a work trip. No hotel or brand named. I captured the visible search queries as well as the responses.

This was a deliberately small pilot. There was one account per profile; the chat defaults were not changed.

I can’t separate the effect of the account itself from the effect of personalization because I only ran one pass at each; however, these were free accounts and all brand new; besides the priming questions, there had been no previous activity.

There were some useful things to investigate.

### The Searches Weren’t The Same

Rather than looking solely at the answers, I captured the search queries ChatGPT issued when answering the question.

On the first regular-chat submission, these were the hotels named in the captured queries, alongside the hotel recommendations in the responses. I’ve anonymized them, using the same letter for each hotel throughout.

There was quite a bit of commonality in the results. Hotel B featured in all three verifiable first responses, for example. But there were differences even though none of the hotels had been named in the prompt.

As well as searching for individual hotels, the control account looked up landmarks, visitor attractions and venues. It appeared to stray much further.

Across all three control submissions from that account, nine of the 19 captured query occurrences (47.37%) were for entities other than hotels. Among the three persona accounts, all 22 captured regular-chat query occurrences were hotel names.

That’s an interesting difference in the apparent breadth of the searches.

### How Consistent Were The Searches?

I repeated the same question in new chats . For the three accounts where I have three usable regular-chat query sets, I measured the amount of overlap between each pair of sets.

The metric here is the number of exact query strings shared between two sets, divided by the number of distinct strings across them. Small variations in naming can affect the scores. Treating two versions of the same hotel name as equivalent raises the control’s overlap to 47.20%.

We’ve got more variation within some of these accounts than the simple first-response comparison might suggest. Which is potentially useful context if we’re interested in measuring personalization.

### How Consistently Did The Responses Reflect The Earlier Conversations?

The variation in the shortlists is only part of the picture. I went back to all three saved regular-chat answers from the family, business and control accounts to look at the reasons for recommending the hotels and the booking advice given.

The family and business framing was present in each of their three recorded responses, even though the strength of the framing varied and the hotels changed. The control gave fairly conventional luxury travel advice. The third response did ask generally about family or friends, but didn’t assume the same specific family circumstances.

The family account’s second response was particularly striking. ChatGPT asked whether I was traveling with the children, aged five and eight. Those were the exact ages supplied in earlier conversations . It also suggested checking that connecting rooms were guaranteed in writing, echoing a specific question from the priming sessions.

For me, that’s a more useful observation than whether the same set of hotel names appeared in all three responses.

### The Reasons For A Recommendation Matter

On the third submission, the family and control accounts recommended exactly the same three hotels, in the same order: D, A and F.

But in the family account’s answer, it added a particular consideration for anyone traveling with children. Two of the three hotels had been highlighted for their family suites or multi-bedroom accommodation.

The control account’s answer made no comparable accommodation recommendation for children. The hotels were presented in terms of heritage, iconic experiences and resort-style relaxation.

The fact that the numbered shortlists were identical, despite differences in the rationale, raises the possibility that recommendations may sometimes be justified in a personalized, post-hoc way. We don’t have enough evidence to establish that this is happening, but it’s a distinction worth investigating.

Another interesting comparison came from Hotel G, which featured in both the family account’s second shortlist and the business account’s first. The family response emphasized its family pool and room options, whereas the business response framed it as a quieter working base. Although it appeared third in both numbered lists, the business response subsequently placed it second in its personal booking advice.

A mention-based metric would record the same property in both cases, but wouldn’t capture these differences in the rationale or distinguish the shortlist position from the stated booking preference.

There is a difference between being recommended somewhere and being recommended for something .

### On Memory

Once the experiment was complete, I generated the memory from each of those accounts to understand how the memory itself related to the outputs:

Specificity of the priming prompts does seem to have left more of an impression on the memory – albeit, a small sample – as the Vegan memory listed fewer concrete facts, moreover just preferences.

Facts may well shape recommendations more than preferences.

### Is The Personalized Reasoning Supported By The Websites?

Do the persona-specific aspects of the responses have anything to do with the content available on the hotels’ websites?

After the experiment, I captured the readable text from the 22 relevant pages using a real browser and Mozilla Readability. I compared content from those pages with the prompt outputs.

I was looking for two different things:

- What might have come from the user’s earlier conversations, and

- What information about the hotels was actually available to substantiate the resulting recommendation.

The context and the factual content aren’t the same thing. The fact that the simulated children were five and eight is something I’d previously told ChatGPT. The availability of a family suite or a dedicated children’s pool is information that can be substantiated independently of that history.

Similarly, the business account’s first response discussed checking for a proper desk and an early breakfast. There was relevant material about working spaces and meeting facilities on several of the captured sites and a third-party review, but the response didn’t establish that every hotel offered those particular things in the way the traveller wanted.

ChatGPT had retrieved the page containing the information to gain confidence in the answer, even if it didn’t explicitly mention/cite it.

The vegan example was more cautious still: the response advised checking the dietary arrangements rather than claiming that appropriate menus definitely existed. I couldn’t find explicit vegan content on the captured property landing pages of the recommended hotels. A separate property had a dedicated vegan menu PDF, but it wasn’t among the three hotels named in that response.

Where there isn’t enough specific information from the recommended hotels to answer the need (in memory), the generated response prompted the user to check for themselves.

Could this be related to model, effort-level, or the paid (free) tier implications? Clearly, vegan choices weren’t being used as a hard constraint here, and (at least in this instance) there was no sign that other, more concrete options formed the final output. Possibly an opportunity to improve prominence of dietary information.

There was also a difference between some of the pages cited and the pages on which relevant information actually appeared.

For Hotel A, the family suite information was available on a dedicated accommodation page and family guide, while its property homepage was among the captured citations. Hotel G’s family and accommodation pages contained information about its family pool and connecting rooms. Its meetings page described business facilities, but its homepage, which was cited in the business response, emphasised leisure and tranquillity instead.

The passages that inform a recommendation are not necessarily found on those URLs cited in the final response.

What it does illustrate is why analyzing the information available across a site, as well as the pages cited in the final answers, might matter when trying to understand the reasons associated with a recommendation.

Looking at the captured content, there are some interesting, albeit tentative, indications that the specificity of the information available might be a differentiating factor. Hotel H was recommended ahead of Hotel G for the family persona. Both had dedicated family content, but Hotel H went further in documenting specific children’s activities, age suitability, pricing and dedicated facilities. Similarly, two of the more frequently recommended hotels for the business persona had identifiable evidence of workspaces, power sockets and business facilities across first- and third-party sources.

Whilst we can’t establish that this information influenced selection or ordering, it raises an interesting question for content optimization: is communicating your suitability for a particular audience enough, or does providing tangible evidence of that suitability make you a stronger candidate for recommendation ? This feels intuitive and worthwhile, doesn’t it?

### What Can We Take Away From This?

We can see that x4 accounts with different history (well, x1 with none at all) do generate different recommendations and rationales for doing so.

Even with a small test, the recommendations I’d want to take forward:

- IF memory plays a part in search term selection and output results, you need to optimize for inferred interests , not for what is explicitly prompted.

- Small facts can have considerable value. A proper desk for a business traveller or guaranteed connecting rooms for a family are relatively minor details that could influence whether a brand is recommended, how it is positioned or what caveats accompany the recommendation.

- Memories are likely hardened and refined over time; building nuanced buyer personas may be super-useful; just don’t fall into the trap of over-optimizing for a narrow view.

The experiment doesn’t prove that these different conversational histories caused the difference in search queries or hotel recommendations. The test was too small to be categorical here – but worth being alive to the possibilities.

#### Future Considerations

I tried to account for some of the probabilistic nature of chatbots by repeating the test query x3 times per account, but it’s not a super-effective way to control for this as these conversations then became mentioned in memory, therefore making the finding less reliable.

Creating multiple accounts per persona, then reviewing this data again, would provide more of a window into how result search, selection, “ranking” and rationale may change between buyer profiles.

What I think is worth pursuing is the relationship between three things:

- The searches: What the user asks and what we can observe ChatGPT looking up.

- The recommendations: Which brands appear, in what order, and with what consistency across different accounts and repeated prompts.

- The rationale: Why a particular brand is recommended, and which attributes or needs the response associates with it.

There’s value in collecting all three. If we’re only reporting that a brand featured in a certain percentage of responses , we may miss the difference between being visible to different types of users and being positioned differently for those users.

A larger experiment with matched accounts and settings would help establish how much of that variation we can actually attribute to personalization. There is a significant challenge in the test design and data capture, but even these “lab conditions” suggest that context can play a part.

For now, I think the more useful observation is simply that holding the prompt constant doesn’t necessarily hold the experience constant.

More Resources:

- From Visibility Engineering To Preference Engineering: The Rise Of The Infinite Tail

- AI Search Optimization Isn’t The Hard Part – It’s Getting Buy-In

- Brands Are Tracking AI Visibility, But Are They Measuring The Right Things?

This post was originally published on AI Search Marketing with Chris Green .

Featured Image: RobinRmD/Shutterstock

Category SEO AI Search

Read Full Bio

Chris Green Technical Director & Senior Consultant at Torque Partnership

## 原文链接

[Read original](https://www.searchenginejournal.com/your-ai-prompt-isnt-the-search-query/602358/)
