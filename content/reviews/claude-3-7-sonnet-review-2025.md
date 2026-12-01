---
title: "Claude 3.7 Sonnet Review (2025): One Model, Two Speeds of Thinking"
description: "Our Claude 3.7 Sonnet review covers extended thinking, coding, writing, limits, and pricing, and when the hybrid reasoning model beats o1 or DeepSeek R1."
date: 2025-02-28
updated: 2026-11-26
categories: ["Reviews"]
tags: ["claude", "anthropic", "claude-3-7-sonnet", "reasoning models", "ai coding", "ai-assistants"]
affiliate_disclosure: true
faqs:
  - question: "Is Claude 3.7 Sonnet free to use?"
    answer: "Yes, in standard mode. Free claude.ai users get Claude 3.7 Sonnet with tighter usage limits. Extended thinking mode needs a paid plan such as Claude Pro. Developers pay per token through the API."
  - question: "When should I turn on extended thinking?"
    answer: "Use it for problems that benefit from working step by step: tricky debugging, math, multi-step analysis, planning, and anything where a fast answer is often wrong. Leave it off for drafting, summarizing, quick questions, and routine edits, where it adds wait time without improving the answer much."
  - question: "Is Claude 3.7 Sonnet better than OpenAI's o1 or o3-mini?"
    answer: "It depends on the task. In our testing Claude 3.7 Sonnet was the most practical choice for real-world coding and for writing, while OpenAI's reasoning models stayed competitive on pure math and logic puzzles. Claude's advantage is having one model that can answer fast or think long, instead of switching between models."
  - question: "What is Claude Code?"
    answer: "Claude Code is a command-line tool Anthropic released alongside Claude 3.7 Sonnet as a limited research preview. It runs in your terminal, reads your codebase, and can edit files and run commands as an agent. It's early and billed by API usage, so treat it as an experiment for now."
---

Anthropic released **Claude 3.7 Sonnet** on February 24, and it's the company's most interesting release since Claude 3.5 Sonnet became many developers' default coding model last year. The headline is what Anthropic calls **hybrid reasoning**. Instead of shipping a separate "thinking" model the way OpenAI did with o1, Claude 3.7 Sonnet is one model that can either answer right away or think step by step before responding, and you choose which.

I've spent the past few days using it for coding, long-form writing, and analysis work, side by side with ChatGPT and DeepSeek R1. Here's where it stands.

## What it is

Claude 3.7 Sonnet replaces Claude 3.5 Sonnet as Anthropic's flagship model in claude.ai and the API. It works in two modes:

- **Standard mode** behaves like an upgraded 3.5 Sonnet: fast, conversational, strong at writing and code.
- **Extended thinking mode** has the model reason through the problem first. In claude.ai you can watch that reasoning as it happens before the final answer appears.

In the API, developers can set a **thinking budget**, a cap on how many tokens the model may spend reasoning. That gives you direct control over the trade-off between speed, cost, and depth, which no other major model currently offers in quite this form.

If you used 3.5 Sonnet, the general feel will be familiar. Our [Claude 3.5 Sonnet vs GPT-4o comparison](/compare/claude-3-5-sonnet-vs-gpt-4o-2024/) is a good baseline for what carried over.

## Key features

**Hybrid reasoning.** One model, two modes, toggled per conversation in claude.ai or per request in the API. You don't need to remember which model is the "smart slow one" and which is the "fast one."

**Visible thinking.** Extended thinking shows the reasoning instead of just a spinner. It's useful for checking how the model reached its answer and for catching a wrong assumption early. It also makes long waits easier to sit through.

**Stronger coding.** Anthropic focused heavily on real-world software tasks: multi-file changes, front-end work, and following existing project conventions. Benchmarks aside, the improvement over 3.5 Sonnet was obvious in my own projects.

**Longer outputs.** The model can write much longer responses than before, and the API offers a beta for very long outputs. That helps with generating full files, long reports, or detailed plans in one pass.

**Claude Code (research preview).** Alongside the model, Anthropic released Claude Code, an agentic command-line tool that can read a repository, edit files, run tests, and commit changes. It's a limited preview, but it shows clearly where Anthropic is heading.

**Same 200K context window.** Large enough to hold a substantial codebase excerpt or several long documents at once.

## How it performed

**Coding.** This is where 3.7 Sonnet is strongest. Given a mid-sized TypeScript project and a feature request touching five files, it produced a working change with fewer back-and-forth corrections than any model I've used. Extended thinking helped noticeably on a nasty race-condition bug, where it reasoned through the event ordering before proposing a fix.

There's one quirk: it's eager. Ask for a small fix and it may also refactor nearby code, add error handling, or restructure a component you didn't mention. That's helpful in a greenfield project and frustrating in a codebase with strict review standards. Saying "change only what's needed" helps.

**Writing.** Standard mode is still among the best writing models available. It's natural, less formulaic than GPT-4o, and good at matching a given tone. Extended thinking adds little for most writing tasks. I left it off.

**Analysis and reasoning.** On multi-step business questions, such as building a pricing model from messy assumptions or comparing scenarios, extended thinking produced more careful, better-structured answers. On competition-style math, OpenAI's reasoning models and DeepSeek R1 remain strong. Our [DeepSeek R1 vs OpenAI o1 comparison](/compare/deepseek-r1-vs-openai-o1-2025/) covers that end of the market.

**Speed.** Standard mode is quick. Extended thinking can take from several seconds to over a minute on hard problems, so treat it as a tool for problems that deserve the wait.

## Pros

- One model covers both fast answers and deep reasoning, with no model-switching
- Excellent at practical, multi-file coding work
- Visible reasoning makes the answers easier to check and trust
- Writing quality is still a standout
- API thinking budgets give developers fine control over cost and latency
- API pricing is unchanged from 3.5 Sonnet despite the upgrade

## Cons and limitations

- **No built-in web search in claude.ai.** ChatGPT and Perplexity can look things up, but Claude still works only from its training data and what you give it.
- **Extended thinking is paid-only** in the apps, and it uses up your usage allowance faster.
- **Usage limits on Claude Pro** can still bite during heavy sessions, especially long coding conversations with large files.
- **Overeager edits** in code, as described above.
- **No image generation and no voice mode** in the Claude apps. ChatGPT is still the more complete all-in-one assistant.
- **Thinking costs tokens.** In the API, reasoning tokens are billed as output, so a large thinking budget can raise costs on high-volume workloads.

## Pricing

As of February 2025, approximately:

- **Free:** Claude 3.7 Sonnet in standard mode, with limited usage.
- **Claude Pro:** about $20/month (a bit less billed annually). It includes extended thinking and higher limits.
- **Team:** about $30 per user per month (less billed annually), with a minimum seat count. It adds admin controls and higher limits.
- **Enterprise:** custom pricing.
- **API:** about $3 per million input tokens and $15 per million output tokens, the same as 3.5 Sonnet. Thinking tokens are billed as output.

Check Anthropic's site before you commit. AI pricing changes often.

## Who it's for

- **Developers** who want the strongest practical coding assistant available right now, in chat, in their IDE, or through the API
- **Writers and marketers** who care about natural prose and tone control
- **Analysts and consultants** who need careful multi-step reasoning on business problems without switching between separate reasoning and chat models
- **Teams building on the API** who want to tune the speed and depth trade-off per request

It's a weaker fit if you need live web research, image generation, or voice conversations in the same app. ChatGPT still covers more of those in one place. Our [ChatGPT vs Claude comparison](/compare/chatgpt-vs-claude/) goes through that trade-off in detail.

## Verdict

Claude 3.7 Sonnet is a meaningful upgrade, not a minor version bump. Hybrid reasoning is a smarter design than separate "fast" and "thinking" models: you keep one model in one conversation and decide how hard it should think. For coding in particular, it's the model I'd pick today.

It isn't the best all-in-one assistant. The missing web search, image generation, and voice keep ChatGPT ahead as a general-purpose tool. For coding, writing, and serious analysis, though, Claude 3.7 Sonnet is at or near the top of the field, and if you used 3.5 Sonnet, upgrading costs you nothing extra.

**Rating: 4.5/5.** It's the best current model for practical coding and a strong reasoning option, but the Claude app still lacks features ChatGPT has.
