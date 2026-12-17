---
title: "ChatGPT Atlas Review (2025): OpenAI's Browser, Three Weeks In"
description: "Our ChatGPT Atlas review: the sidebar assistant, browser memories, agent mode, privacy controls, and whether OpenAI's Mac browser can replace Chrome."
date: 2025-11-12
updated: 2026-06-18
categories: ["Reviews"]
tags: ["chatgpt atlas", "openai", "ai browsers", "chatgpt", "agent mode"]
affiliate_disclosure: true
faqs:
  - question: "Is ChatGPT Atlas free?"
    answer: "Yes. The browser itself is free for anyone with a ChatGPT account, including free users, and the sidebar assistant works on the free plan within normal ChatGPT limits. Agent mode, which lets ChatGPT click through websites for you, is a preview feature limited to paid plans such as Plus and Pro."
  - question: "Is ChatGPT Atlas available on Windows or iPhone?"
    answer: "Not yet. Atlas launched on macOS only in October 2025. OpenAI has said Windows, iOS, and Android versions are coming, but there was no release date as of November 2025."
  - question: "Does ChatGPT Atlas see everything I browse?"
    answer: "Only when you let it. The sidebar reads the page you're on when you open it, and browser memories, which let ChatGPT remember details from sites you visit, are opt-in. You can hide specific sites from ChatGPT, browse in an incognito window, and view or delete stored memories in settings."
  - question: "Is it safe to use agent mode on logged-in accounts?"
    answer: "Use it with care. Agentic browsers are vulnerable to prompt injection, where hidden instructions on a web page try to steer the agent. Atlas pauses on some sensitive sites and offers a logged-out mode, but we'd keep agent tasks away from banking, email, and anything you can't easily undo."
---

OpenAI released ChatGPT Atlas on October 21, 2025, and it's the most serious attempt yet to make a chatbot the center of a web browser rather than a feature bolted onto one. We've used it as our main Mac browser for about three weeks. Short version: the sidebar assistant is excellent, agent mode is promising but slow, and the privacy trade-offs deserve more thought than the launch coverage gave them.

## What Is ChatGPT Atlas?

Atlas is a Chromium-based browser for macOS with ChatGPT built into every part of it. The new-tab page is a ChatGPT prompt box. An "Ask ChatGPT" button opens a sidebar that can read whatever page you're on. Text fields get inline help for rewriting drafts. And on paid plans, agent mode lets ChatGPT take over a tab and do multi-step tasks for you.

Because it's built on Chromium, websites render the way they do in Chrome, and setup takes a few minutes: Atlas offers to import bookmarks, saved passwords, and history from your existing browser on first launch.

## Key Features

### The ChatGPT sidebar

This is the feature that earns Atlas a place in your dock. Open any page, click Ask ChatGPT, and ask about what you're looking at: "summarize this thread," "what are the cancellation terms in this contract," "compare this laptop's specs to the one I looked at yesterday." You don't copy and paste anything, and the answer stays docked beside the page while you scroll.

It's the same experience extensions have promised for two years, but tighter. The sidebar knows which tab you mean, handles long pages well, and keeps a conversation going as you move between pages.

### Search from the new tab

Typing in the address bar or new tab gives you a ChatGPT answer first, with tabs to switch to traditional link results, images, videos, and news. If you already use [ChatGPT search](/tutorials/chatgpt-search-guide-2024/) for research questions, this will feel natural. For navigational queries ("delta baggage policy") we still wanted plain links faster than Atlas gives them, and the link results are less useful than Google's.

### Browser memories

When enabled, Atlas lets ChatGPT remember facts from pages you visit so it can use them later. Ask "what was that Japanese knife I was reading about last week?" and it can find it. In practice this was useful a handful of times and mildly unnerving the rest. It's off by default, you can review and delete individual memories, and a toggle in the address bar hides any site from ChatGPT entirely.

### Agent mode (preview)

On Plus, Pro, and Business plans, agent mode lets ChatGPT operate the browser: open tabs, click, fill forms, and work through a task while you watch or do something else. It's a descendant of the agent work we covered in [ChatGPT Agent vs Manus](/compare/chatgpt-agent-vs-manus-2025/), but running in your own browser, which means it can use sites you're already signed into.

It handled our research-style tasks well: gathering five hotel options under a budget into a comparison, pulling ingredients from a recipe into a grocery cart, collecting citations from a set of open tabs. It struggled with anything involving date pickers, multi-step checkout, or pop-ups, and it's slow. A task you'd finish in three minutes can take ten. OpenAI built in limits: the agent can't run code in the browser, download files, or install extensions, and it pauses on certain sensitive sites such as banks.

## Pros

- **Best-in-class page assistant.** Asking questions about the current page without copy-paste is a genuine daily time-saver.
- **Painless switch.** Chromium rendering plus one-click import means almost nothing breaks.
- **Agent mode uses your real sessions.** Unlike cloud agents, it can work inside sites you're logged into.
- **Clear privacy controls.** Memories are opt-in, per-site hiding is one click, and incognito windows don't save history or memories.
- **Free to start.** The core browser and sidebar don't require a subscription.

## Cons and Limitations

- **macOS only.** No Windows, iOS, or Android at launch, which rules it out as a cross-device browser for most people.
- **Prompt injection is unsolved.** Security researchers flagged within days that malicious pages can try to hijack agentic browsers with hidden instructions. OpenAI acknowledges this is an open problem. It's not specific to Atlas, but Atlas puts an agent closer to your logged-in accounts than most tools.
- **Agent mode is slow and brittle.** Fine for delegating low-stakes errands, frustrating for anything time-sensitive.
- **Missing browser basics.** Tab management, profiles, and power-user features feel thin next to Chrome, Arc, or Edge.
- **Search isn't a full Google replacement.** Good for questions, weaker for quickly finding a specific site.
- **Concentration of data.** Your browsing context, chats, and memories all live with one company. Whether that's acceptable is a personal call.

## Pricing

As of November 2025, approximately:

- **Free plan:** Atlas, the sidebar, search, and memories, within the usual ChatGPT free limits.
- **Plus (around $20/month):** higher limits plus agent mode preview.
- **Pro (around $200/month):** highest limits and priority access to agent features.
- **Business/Enterprise:** available, with admin controls determining access.

There's no separate charge for the browser. Check OpenAI's pricing page for current plan details, since limits on agent tasks shift frequently during a preview.

## How It Compares

Atlas arrived in a crowded few months. Perplexity's Comet, which became free for everyone in early October, is the closest rival and leans harder into research and citations. The Browser Company's Dia offers a similar sidebar-first approach with a lighter feel. Microsoft has a Copilot Mode in Edge, and Google is adding Gemini to Chrome. If you liked the AI-first idea behind Arc Search, all of these are the desktop evolution of it.

Atlas's advantage is the ChatGPT account you already have: your chat history, custom instructions, and projects come with you. Its disadvantage is that it's the newest browser of the bunch and the least complete as a browser.

## Who It's For

- **Heavy ChatGPT users on a Mac.** If you already have ChatGPT open in a tab all day, Atlas removes the copy-paste step. That alone justifies trying it.
- **Researchers, students, and analysts** who read lots of long pages and want summaries and comparisons on demand.
- **Early adopters curious about browser agents**, provided they keep agent tasks low-stakes.

It's not for Windows or mobile-first users, people who want maximum privacy, or anyone who relies on Chrome extensions and profiles for work.

## Verdict

ChatGPT Atlas is the most convincing argument so far that a chatbot belongs inside the browser rather than beside it. The sidebar is good enough that going back to copy-paste feels clumsy. Agent mode is a credible preview of where things are headed, but it's not yet something we'd trust with important accounts, and the prompt-injection problem is a reason for caution rather than panic.

Our recommendation: install it as a second browser on your Mac and use it for reading and research. Keep your main browser for banking, work accounts, and anything you'd be upset to see an agent click on. If you want background on the agent side of this story, our [Operator vs Claude Computer Use comparison](/compare/openai-operator-vs-claude-computer-use-2025/) covers how browser agents got here. For the underlying assistant, see our [ChatGPT review](/reviews/chatgpt-review/).

**Rating: 4/5.** A strong first release held back by platform limits and an unsolved security question.
