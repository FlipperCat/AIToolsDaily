---
title: "GPT-5 Review (2025): Smarter by Default, Messier at Launch"
slug: "gpt-5-review-2025"
description: "Our GPT-5 review: the auto-routing model in ChatGPT, coding and writing quality, the bumpy launch, API pricing, and who should upgrade."
date: 2025-08-21
updated: 2026-11-14
categories: ["Reviews"]
tags: ["gpt-5", "chatgpt", "openai", "llm", "ai-coding", "openai-api"]
affiliate_disclosure: true
faqs:
  - question: "Is GPT-5 free to use?"
    answer: "Yes, with limits. Free ChatGPT users get GPT-5, but after a usage cap they are switched to a smaller GPT-5 mini model until the limit resets. Plus and Pro subscribers get much higher limits and more control over when the model reasons longer."
  - question: "What is the difference between GPT-5 and GPT-5 Thinking?"
    answer: "In ChatGPT, GPT-5 is a system that routes each request either to a fast model or to a deeper reasoning model. GPT-5 Thinking forces the reasoning mode, which is slower but better for multi-step problems like math, debugging, and careful analysis. Most everyday questions don't need it."
  - question: "Can I still use GPT-4o in ChatGPT?"
    answer: "After user pushback in the days following launch, OpenAI brought GPT-4o back as an option for paid subscribers. Free users are on GPT-5. OpenAI has signaled it will give notice before retiring older models in the future, but availability can change."
  - question: "Is GPT-5 better than Claude for coding?"
    answer: "They are close, and the answer depends on the task. GPT-5 is strong at front-end generation and fixing bugs across a codebase, while Claude Opus 4.1 remains a favorite for long agentic coding sessions. Try both on your own repository before committing a team to one."
---

OpenAI released GPT-5 on August 7, and it replaced almost everything in the ChatGPT model picker overnight. Two weeks in, the picture is clearer than it was on launch day. GPT-5 is a real improvement for most everyday work, especially coding and anything where the old models made things up. The rollout, though, was one of OpenAI's roughest.

This review covers what GPT-5 is, how it performs in practice, where it still falls short, and what it costs as of August 2025.

## What GPT-5 Is

GPT-5 is less a single model than a system. In ChatGPT, every message goes through a router that decides whether to answer with a fast model or hand the request to a deeper reasoning model. In practice:

- Simple questions get quick answers, similar in speed to [GPT-4o](/gpt-4o-review-openais-omni-model-explained-2025/).
- Harder requests, or prompts that ask it to "think hard," trigger longer reasoning, like the o-series models.
- You can also pick **GPT-5 Thinking** directly to force the reasoning mode.
- **GPT-5 Pro**, available on the Pro plan, reasons longer still for the hardest problems.

This removes the old model-picker puzzle where you had to know the difference between GPT-4o, o3, o4-mini, and the rest. For most users that is a genuine usability win, even if power users miss the control.

## Key Features

- **Automatic reasoning.** The router decides how hard to think, so you don't have to choose a model.
- **Better coding.** Noticeably stronger at generating complete front-end apps from a single prompt and at tracking down bugs in larger codebases. It also appeared in popular coding tools on day one.
- **Fewer confident errors.** OpenAI says GPT-5 hallucinates less and is more willing to say it doesn't know. In our use, made-up citations and invented API methods were less frequent than with GPT-4o, though not gone.
- **Less sycophancy.** It pushes back more and flatters less, a deliberate change after earlier complaints about overly agreeable answers.
- **Personalities (preview).** Preset response styles you can switch on if the default tone doesn't suit you.
- **API family.** Developers get `gpt-5`, `gpt-5-mini`, and `gpt-5-nano`, plus new controls for reasoning effort and response verbosity.

## Performance in Practice

**Coding** is where GPT-5 feels most improved. Asked to build a small dashboard or a landing page, it produces cleaner layouts and more complete code than earlier OpenAI models. On bug-fixing, the reasoning mode traces problems across several files instead of patching the first suspicious line. It is in the same league as [Claude Opus 4](/reviews/claude-opus-4-review-2025-anthropics-best-model-for-long-hard-work/) and Anthropic's new Opus 4.1. Which one wins depends on the codebase and the workflow more than on leaderboard positions.

**Writing** is more controlled and less padded. GPT-5 follows formatting instructions more closely and is better at keeping a consistent voice in long documents. Some users find the default tone flatter than GPT-4o. That is a matter of taste, and the personality presets and custom instructions help.

**Research and analysis** benefit from the reasoning mode. Multi-step questions, such as comparing contract terms or checking a spreadsheet's logic, get more careful, structured answers. The trade-off is speed: thinking responses can take noticeably longer.

**Everyday chat** feels similar to before, which is the point. The router keeps simple questions fast.

## The Launch Problems

GPT-5's first week was rocky, and it's worth knowing what happened:

- **The router misfired at launch.** OpenAI said the automatic switcher broke for part of launch day, which made GPT-5 seem worse than it was for many early users.
- **Old models vanished without warning.** Many users relied on GPT-4o's warmer style or on specific o-series models for their workflows. Removing them overnight caused a backlash, and OpenAI restored GPT-4o for paid users within days.
- **Tight limits at first.** Plus subscribers hit the GPT-5 Thinking cap quickly. OpenAI raised it shortly after.
- **Presentation errors.** Some launch-event charts were visibly wrong, which didn't help trust.

Most of these issues are fixed or improving. The lesson for teams is to avoid building workflows that depend on one specific ChatGPT model staying available.

## Pros

- Strong all-around upgrade, especially for coding and reasoning-heavy work
- Removes the confusing model picker for most users
- Fewer hallucinations and less flattery than GPT-4o
- Free users get access to a frontier model, with limits
- Competitive API pricing for its capability level

## Cons / Limitations

- The router sometimes under-thinks hard questions unless you ask for reasoning or pick Thinking manually
- Default tone feels flatter to some long-time users
- Launch instability and model removals damaged trust
- Reasoning mode is slow for quick back-and-forth
- Still makes factual mistakes, so verify anything important

## Pricing (approximate, as of August 2025)

| Plan | Price | GPT-5 access |
|---|---|---|
| Free | $0 | GPT-5 with usage caps, then GPT-5 mini |
| Plus | ~$20/month | Higher limits, GPT-5 Thinking, legacy models |
| Pro | ~$200/month | Unlimited GPT-5 (subject to abuse limits), GPT-5 Pro |
| Team / Enterprise | ~$25-30/user/month and up | Business controls, higher limits |

**API (per 1M tokens, approximate):** `gpt-5` around $1.25 input / $10 output, `gpt-5-mini` around $0.25 / $2, and `gpt-5-nano` around $0.05 / $0.40. Prices change, so check OpenAI's pricing page before you budget.

Whether Pro is worth $200 depends on how much you use GPT-5 Pro's extended reasoning. For most people, Plus with occasional Thinking requests covers it. If you need a model you can run privately, OpenAI also released open-weight gpt-oss models this month. Our [guide to running gpt-oss locally](/tutorials/how-to-run-openais-gpt-oss-models-locally-2025-ollama-lm-studio-and-what-to-expect/) covers the setup.

## Who It's For

- **Developers:** Yes. GPT-5 belongs on your shortlist for coding work, through ChatGPT, the API, or your editor.
- **Knowledge workers on Plus:** You get an upgrade automatically. Learn when to switch to Thinking for harder tasks.
- **Free users:** You get a much more capable model than before, within the caps.
- **Teams with automated workflows:** Pin API model versions and test before switching. Don't rely on ChatGPT's model lineup staying the same.
- **People who preferred GPT-4o's personality:** It's back for paid users, but plan for eventually moving on.

## Verdict

GPT-5 is the most useful model OpenAI has shipped, and the automatic routing makes ChatGPT easier to use for most people. The coding and reliability gains are real. The launch handling was not: removing models overnight and a broken router on day one turned a strong release into a week of complaints.

If you compared ChatGPT and Claude earlier this year (see our [ChatGPT vs Claude comparison](/compare/chatgpt-vs-claude/)), it's worth testing again. GPT-5 has closed most of the gaps, though on long agentic coding work the two are still close. For most users the recommendation is simple: use GPT-5 for everyday work, switch to Thinking for anything hard, and keep checking facts.
