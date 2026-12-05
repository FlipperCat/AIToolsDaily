---
title: "How to Do a SWOT Analysis With ChatGPT (2023): A Step-by-Step Guide"
description: "Use ChatGPT to build a SWOT analysis that's specific, not generic: the prompts to use, how to pressure-test the output, and how to turn it into a plan."
date: 2023-06-14
updated: 2026-04-07
categories: ["Tutorials"]
tags: ["chatgpt", "swot-analysis", "business-strategy", "prompts", "small-business"]
affiliate_disclosure: true
faqs:
  - question: "Can ChatGPT do a SWOT analysis on its own?"
    answer: "It can produce one in seconds, but a SWOT built only from a company name will be generic, and its claims about competitors or markets may be outdated or wrong. ChatGPT is most useful as a structured thinking partner. You supply the real facts, and it organizes them, spots gaps, and challenges your assumptions."
  - question: "Should I use GPT-3.5 or GPT-4 for a SWOT analysis?"
    answer: "GPT-4 is noticeably better at this kind of reasoning. It weighs tradeoffs, notices contradictions, and produces fewer filler bullet points. GPT-3.5 is fine for a first draft or a quick brainstorm. If you have ChatGPT Plus, use GPT-4 for the pressure-testing and strategy steps, where quality matters most."
  - question: "Is it safe to paste business data into ChatGPT?"
    answer: "Be careful. Don't paste confidential financials, customer data, or anything covered by an NDA. You can turn off chat history in ChatGPT's settings so conversations aren't used for training, but the safest habit is to summarize sensitive details in general terms, like 'revenue grew modestly' instead of exact figures."
---

A SWOT analysis (Strengths, Weaknesses, Opportunities, Threats) is one of the most common planning exercises in business and one of the most commonly wasted. Most SWOTs end up as four boxes of vague bullet points ("strong team," "competitive market") that nobody looks at again.

ChatGPT can make the exercise faster, but only if you use it well. Ask it for "a SWOT analysis of my bakery" and you'll get a SWOT for every bakery on earth. This guide shows a better process: you provide the specifics, ChatGPT structures them and pushes back, and you finish with priorities you can act on.

We've used this process for a small e-commerce brand, a local services business, and a side project. It takes about 30–45 minutes.

## What You'll Need

- **ChatGPT** (free or Plus). GPT-4 on the Plus plan gives better results for the analysis steps. Our [GPT-4 vs GPT-3.5 comparison](/compare/gpt-4-vs-gpt-3-5-2023/) explains the difference.
- **Your real inputs:** recent numbers (even rough ones), customer feedback, what competitors are doing, and what's been going wrong.
- **A doc or spreadsheet** to save the final version. Don't leave your strategy sitting in a chat thread.

One limitation to keep in mind: ChatGPT's knowledge has a training cutoff (September 2021 for the current models), and it can't look up your competitors' latest moves. Anything about the current market has to come from you.

## Step 1: Write a Context Brief

This is the step that separates a useful SWOT from a generic one. Before asking for any analysis, give ChatGPT a short brief. Copy this template and fill it in:

```
I'm going to do a SWOT analysis for my business. Here's the context:

- Business: [what you sell, to whom, where]
- Size: [team size, rough revenue range, years operating]
- Goal for the next 12 months: [the one thing that matters most]
- What's working: [3-5 specific things, with evidence if possible]
- What's not working: [3-5 specific problems]
- Customers say: [paraphrased feedback, reviews, complaints]
- Competitors: [2-4 names and what they do differently]
- Market changes I've noticed: [trends, regulation, costs, tech]

Don't write the SWOT yet. First, ask me up to 8 questions about anything
important that's missing.
```

The last line matters. Letting ChatGPT interview you surfaces things you forgot: supplier risk, a dependency on one big customer, a seasonal pattern.

## Step 2: Answer the Follow-Up Questions

ChatGPT will usually ask about things like customer concentration, margins, pricing compared with competitors, and capacity limits. Answer honestly and briefly. "I don't know" is a useful answer, because it often belongs in Weaknesses on its own.

## Step 3: Generate the First Draft

Now ask for the SWOT with constraints that force specificity:

```
Now write the SWOT analysis. Rules:
- 4-6 points per quadrant, no more
- Every point must reference something specific from my context,
  not generic business advice
- Strengths and Weaknesses are internal (things I control)
- Opportunities and Threats are external (market, competitors, economy)
- After each point, add a one-line "evidence:" note showing where it came from
- Flag any point that is your assumption rather than something I told you
```

The "evidence" line is the useful part. Points with weak or missing evidence are either assumptions to check or filler to cut.

## Step 4: Pressure-Test the Draft

A first-draft SWOT is usually too kind to you. Ask ChatGPT to argue against it:

```
Act as a skeptical investor reviewing this SWOT. 
1. Which strengths are actually just "table stakes" every competitor also has?
2. Which weaknesses are understated?
3. What threats am I likely ignoring?
4. Are any items in the wrong quadrant (internal vs external)?
```

This step often changes the analysis more than any other. In our e-commerce test, "fast shipping" moved out of Strengths because every competitor offered it. And "reliance on one ad platform" moved from a footnote to the top threat.

## Step 5: Prioritize

Not every point matters equally. Ask ChatGPT to score them:

```
Score each SWOT point from 1-5 on two dimensions:
impact on my 12-month goal, and how confident we are it's true.
Present as a table, sorted by impact. Then tell me the top 2 items
in each quadrant I should focus on.
```

Treat the scores as a starting point for discussion, not the answer. Adjust them with what you know, then keep the top items.

## Step 6: Turn It Into Strategy With a TOWS Matrix

A SWOT on its own describes your situation. The TOWS matrix turns it into actions by pairing the quadrants:

```
Using the top-priority items, build a TOWS matrix:
- SO strategies: use strengths to capture opportunities
- ST strategies: use strengths to reduce threats
- WO strategies: fix weaknesses by pursuing opportunities
- WT strategies: minimize weaknesses and avoid threats
Give 2 concrete actions per category, each with a first step I could
take this month.
```

The "first step this month" constraint keeps the output concrete. You want "email your 20 best customers about a subscription option," not "explore new revenue streams."

## Step 7: Save and Schedule a Review

Copy the final SWOT, the priority table, and the TOWS actions into a document. Put a calendar reminder to revisit it in a quarter. Next time, paste the old version into a new chat and ask what has changed. That's much faster than starting over.

## Tips for Better Results

- **Use one chat thread for the whole process** so ChatGPT keeps the context from your brief.
- **Paste in real customer language.** A handful of actual review quotes produces sharper Strengths and Weaknesses than your own summary.
- **Run it twice.** Regenerate the first draft and compare. Points that show up both times are probably real, and points that appear only once deserve a closer look.
- **Do one for a competitor too.** Feed ChatGPT what you know about a rival and ask for their SWOT. Their weaknesses are often your opportunities.
- **Ask for the uncomfortable version.** "What would a blunt consultant tell me that I don't want to hear?" works well.

## Common Pitfalls

**Trusting market "facts" from ChatGPT.** It may confidently state market sizes, growth rates, or competitor details that are outdated or made up. Verify anything you didn't supply before it goes into a plan or a pitch deck.

**Letting it pad the quadrants.** If you don't cap the number of points, you'll get ten per quadrant, most of them filler. Fewer, sharper points are better.

**Mixing internal and external.** "New competitor in town" is a threat, not a weakness. "Slow response to customer emails" is a weakness, not a threat. ChatGPT gets this wrong sometimes. Check it.

**Pasting sensitive data.** Several companies have restricted employee use of ChatGPT this year after staff pasted internal information into it. Summarize instead of pasting raw financials, and consider turning off chat history in settings.

**Stopping at the SWOT.** The four boxes aren't the deliverable. The TOWS actions are.

## Wrapping Up

ChatGPT won't know your business better than you do, but it's very good at organizing what you know, catching what you missed, and arguing with your assumptions. The method is simple: give it a real brief, make it cite evidence, make it argue against the draft, and end with actions. Done that way, you'll get a SWOT you actually use.

If you're deciding whether the paid plan is worth it for this kind of work, see our [ChatGPT Plus vs Free breakdown](/compare/chatgpt-plus-vs-free-2023/). And if the SWOT shows you need a sharper brand, our guide to [naming your business with ChatGPT](/tutorials/name-your-business-with-chatgpt-2023/) uses the same brief-first approach.
