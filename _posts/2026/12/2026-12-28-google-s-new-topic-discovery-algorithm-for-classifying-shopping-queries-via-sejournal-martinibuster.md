---
layout: post
title: "Google’s New Topic Discovery Algorithm For Classifying Shopping Queries via @sejournal, @martinibuster"
date: 2026-12-28T10:17:44+00:00
source: "Search Engine Journal"
source_slug: "search-engine-journal"
generated_from: "GEO-SEO News/Search Engine Journal/2026-12-28/Google’s New Topic Discovery Algorithm For Classifying Shopping Queries via @sejournal, @martinibuster.md"
original_url: "https://www.searchenginejournal.com/googles-new-topic-discovery-algorithm-for-classifying-shopping-queries/603110/"
author: "Roger Montti"
categories:
  - "AI Search"
  - "News"
  - "SEO"
  - "_src_search-engine-journal"
---

# Google’s New Topic Discovery Algorithm For Classifying Shopping Queries via @sejournal, @martinibuster

- Source: Search Engine Journal
- Published: 2026-12-28
- URL: https://www.searchenginejournal.com/googles-new-topic-discovery-algorithm-for-classifying-shopping-queries/603110/
- Author: Roger Montti
- Categories: AI Search, News, SEO

## RSS 摘要

Google developed a new way to categorize shopping queries that offers insights into how AI search understands user intent. The post Google’s New Topic Discovery Algorithm For Classifying Shopping Queries appeared first on Search Engine Journal .

## 原文正文

Google's New Topic Discovery Algorithm For Classifying Shopping Queries Skip to content

12 Steps To Find Out If AI Search Is Sending You Customers

Get The Checklist

- SEJ

- ⋅

- AI Search

## Google’s New Topic Discovery Algorithm For Classifying Shopping Queries

New Google research shows how LLMs can organize natural language queries into meaningful categories without relying on vector embeddings.

Google announced a new way of understanding the context of users’ natural language queries that uses LLMs instead of vector embeddings. The new approach to topic discovery offers a fresh perspective on how to create content that meets users’ needs.

### Why Vector Embeddings Fall Short

Search engines like Google use vector embeddings to convert search queries and web content into mathematical representations of their semantic meaning. They enable Google’s systems to identify semantic similarities between queries and web pages, even when web pages don’t contain the exact keywords used in a search.

However, a recently published blog post by Google identified a shortcoming in conventional vector embeddings for understanding the natural language queries people use with AI search. They explain that vector embeddings represent “what” words people are using but do fail to represent the context of “why” they are searching, which is important for making sense of the near infinite ways people are searching with AI.

The blog post explains:

“The limits of vector embeddings: The “lossy detour”

For decades, unsupervised topic discovery in text corpora has followed a standard playbook:

- Map documents to continuous vector embeddings using methods ranging from TF-IDF and Word2Vec to modern Transformer encoders.

- Perform geometric clustering in vector space using algorithms such as k-means, Gaussian Mixture Models, or (H)DBSCAN.

- Generate human-readable labels for the resulting vector centroids, often using an LLM in recent hybrid architectures.”

Google then describes that this standard way of topic discovery led to bottlenecks that resulted in the loss of semantic nuance and an inability to spot emerging topics.

They explained why:

“1. Loss of fine-grained semantic nuance: Compressing rich, multifaceted text into a single point in vector space inherently discards relational subtleties. Worse, “inverting” a geometric centroid back into a coherent textual description is noisy and often yields vague or unnatural labels.

2. Blindness to emergent topics: Fixed embedding models rely on representations learned during offline pretraining. When novel products, viral trends, new software libraries, or sudden seasonal demands emerge, static embedding distances fail to cluster them cleanly, grouping them into unrelated catch-all buckets.”

So the key insight here is that:

- Standard keyword vector embedding loses contextual semantic meaning.

- The old vector embedding approach does not cluster emerging topics.

Google’s Elizabeth Reid has in the past spoken about Google’s Core Topicality systems and the importance of matching search queries to topically relevant content. Although the blog post confirmed that this new system is in use for Google’s AI Insights feature for the Google Merchant Center, Google has not confirmed that a variant of this kind of system is used in some part of the ranking and retrieval part AI search, which processes natural language queries.

Google’s TopicGPT is used for topic discovery in large sets of documents and their Calliope system is what powers the AI Insights for Merchant Center.

Both can do the following:

- Discover topics in large collections of natural language.

- Identifying hierarchical relationships between topics.

- Create meaningful categories based on the content being analyzed.

- Assign individual documents to categories based on their meaning.

- Create increasingly specific subcategories.

Calliope can dynamically construct a topic hierarchy based on the analyzed data, rather than relying on a predefined taxonomy.

All of those are useful for analyzing natural language data. The Calliope research paper describes limitations due to the cost of processing and that a future direction is to use smaller LLMs. Google’s blog post appears to signal that they have already done that research and are using smaller models to classify all of the queries by using distilled models (where a smaller model is trained on the outputs of a larger model).

They write:

“ To classify queries with high efficiency, we train lightweight distilled classifiers to label the full query volume. This hybrid approach pairs the semantic depth and privacy protections of LLM-synthesized taxonomies with the low latency and compute efficiency required in production.”

The phrase “full query volume” implies that this system can scale.

### How Keyword Topic Algorithm Works

Building on previous research into using LLMs to discover and categorize topics in ways that align with human categorization, they created an algorithm that could do this at scale.

Google explained:

“Instead of projecting text into geometric points, it conducts the entire hierarchy discovery process through recursive discrete LLM operations…”

The topic discovery pipeline has three parts:

- “Abstraction (dimensionality reduction): Maps each input document or query to a compressed semantic representation, such as core keywords, physical product requirements, or situational cues.

- Synthesis (schema proposal): Takes an aggregated collection of abstractions and prompts an LLM to synthesize a candidate topic taxonomy T.

- Assignment (discriminative classification): Uses an LLM to classify each item into the synthesized candidate schema. Items that do not fit are routed to the fallback “Uncovered” bucket.”

#### Screenshot Of Google’s Topic Discovery Framework

The system powering Google’s new shopping AI Insights feature in Google Shopping offers a new perspective to site owners and SEOs for how they consider content and natural language queries. Rather than limit analysis to the “what” part of keyword analysis, there may be utility in focusing on “why” users are searching, which is the context underlying natural language queries.

It may be useful to for site owners and SEOs to incorporate that kind of “why” analysis and apply it to their content strategy.

However, an argument can be made that adding the “why” context may sharply narrow the relevance of content and make it rank for less contexts, so that’s also something to consider.

The blog post ( Embedding-free topic discovery in Google Shopping ) was limited to the narrow context of showing how they used this insight for providing analytics data to merchants in a way that preserved privacy. But the insight contained in the article and the research paper can easily be considered to be useful for SEO for AI Mode and AI Overviews in general.

Featured Image by Shutterstock/FotoField

Category News SEO AI Search

Read Full Bio

SEJ STAFF Roger Montti Owner - Martinibuster.com at Martinibuster.com

I have 25 years hands-on experience in SEO, evolving along with the search engines by keeping up with the latest research, patents and what’s happening in the search results.

## 原文链接

[Read original](https://www.searchenginejournal.com/googles-new-topic-discovery-algorithm-for-classifying-shopping-queries/603110/)
