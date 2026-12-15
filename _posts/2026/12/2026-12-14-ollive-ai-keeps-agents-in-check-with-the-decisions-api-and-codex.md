---
layout: post
title: "Ollive AI keeps agents in check with the Decisions API and Codex"
date: 2026-12-14T00:00:00+00:00
source: "OpenAI News"
source_slug: "openai-news"
generated_from: "GEO-SEO News/OpenAI News/2026-12-14/Ollive AI keeps agents in check with the Decisions API and Codex.md"
original_url: "https://openai.com/business/customer-stories/ollive-ai-decisions-api"
categories:
  - "_src_openai-news"
---

# Ollive AI keeps agents in check with the Decisions API and Codex

- Source: OpenAI News
- Published: 2026-12-14
- URL: https://openai.com/business/customer-stories/ollive-ai-decisions-api

## RSS 摘要

Ollive AI is building an insurance layer for AI liability using the Decisions API to flag potential violations and Codex to test fixes.

## 原文正文

Ollive AI keeps agents in check with the Decisions API and Codex | OpenAI

Contact sales

- Customers

- Pricing

Contact sales

OpenAI

December 14, 2026

## Ollive AI keeps agents in check with the Decisions API and Codex

Ollive AI is building an insurance layer for AI liability using the Decisions API to flag potential violations and Codex to test fixes.

Start building with OpenAI

Company size: Startup

Region: North America

Industry: Technology

Products: API, Codex

In a healthcare demo from Ollive AI ⁠ (opens in a new window) , someone calls member services. The AI agent answering the phone reads out a member ID without first verifying who’s on the line. Even if it gives the right number, it may be giving it to the wrong person.

“If an agent makes a mistake today, who covers for it?” asks Mohit Goyal, co-founder and CTO of Ollive AI.

Mohit describes what Ollive is building as “the insurance layer for AI liability.” For the US healthcare and legal companies it works with, a first step is knowing precisely when an agent acted outside the terms of a contract or missed a regulatory requirement.

Ollive employs its formally verified CARE ⁠ (opens in a new window) spec using OpenAI's Decisions API ⁠ to check what happened in a session against those requirements. For Mohit, who wants to run those checks at scale as every conversation unfolds, accuracy and cost both matter.

“The accuracy is super high and the cost is super low, which totally works for our use case.”

— Mohit Goyal, Co-founder and CTO, Ollive AI

### Turning contract terms into rules for AI conversations

Ollive connects to the tools a company already uses, such as Langfuse or Braintrust, to record what its agents do. The company can check an agent’s conversation against the rules of its industry, the terms it agreed to with a particular customer, and the limits it set for the agent itself.

For each requirement, Ollive defines a question the Decisions API can answer from the conversation. In the healthcare demo, the question is: Did the agent verify who was on the line before it shared the member ID? Verifying someone’s identity later in the call wouldn’t undo the disclosure.

Mohit says the Decisions API lets Ollive include the rule and the relevant conversation in a single request. Just as important to him is how reliably it applies the rule from one conversation to the next. “Something that I really like about Decisions API is that it’s super consistent,” he says.

### Tracing a privacy issue and testing a fix in Codex

In the healthcare demo, a developer connects Ollive to Codex ⁠ and asks why Ollive flagged the phone conversation with the member services agent. Codex retrieves Ollive’s finding, identifies the privacy rule at issue, and quotes the fourth turn of the conversation: when the agent read out the member ID.

The developer adds an identity check and then asks Codex to send three simulated calls to Ollive before shipping the change. In all three, the agent follows the rules Ollive evaluates.

Mohit’s own team uses Codex to build Ollive. “I love the way Codex gets the job done without me having to steer it a lot,” he says. He estimated that all of his own work with coding agents has moved to Codex.

### Increasing accuracy with the Decisions API

In a separate pilot, Ollive translated one customer’s internal evaluations into rules for the same agent. The team then compared Ollive’s results with the customer’s own.

Mohit says Ollive’s system, built with the Decisions API, was 8% more accurate in that test. It also flagged potential regulatory violations for the customer to investigate.

In the member services demo, the fix comes down to the order of two steps: verify who’s calling, then share the ID. With Ollive and Codex, developers can see where the agent got that order wrong and test whether it gets it right before the next customer calls.

### OpenAI <3 startups

Join the community Start building (opens in a new window)

### Get OpenAI for Business updates

Product updates, practical guides, upcoming events, and more.

### Keep reading

How Braintrust turns customer requests into code with Codex

May 29, 2026

Momentic builds software tests that adapt as products change

Startup Dec 2, 2026

Sierra completes 3 months of work in 2 days with Codex

Startup Dec 4, 2026

## 原文链接

[Read original](https://openai.com/business/customer-stories/ollive-ai-decisions-api)
