---
title: "How to Use GitHub Copilot Free (2024): Setup, Limits, and Making 2,000 Completions Last"
slug: "how-to-use-github-copilot-free-2024"
description: "Set up GitHub Copilot Free in VS Code, choose Claude 3.5 Sonnet or GPT-4o, and stretch the monthly completion and chat limits without hitting the wall."
date: 2024-12-21
updated: 2026-10-14
categories: ["Tutorials"]
tags: ["github-copilot", "copilot-free", "vs-code", "ai-coding", "claude-3-5-sonnet", "gpt-4o"]
affiliate_disclosure: true
faqs:
  - question: "What are the limits of GitHub Copilot Free?"
    answer: "As announced in December 2024, Copilot Free includes up to 2,000 code completions and 50 chat messages per month. Limits reset monthly. When you run out, Copilot stops serving that feature until the reset unless you upgrade to Copilot Pro."
  - question: "Can I use Claude in GitHub Copilot Free?"
    answer: "Yes. Copilot Free lets you choose between Anthropic's Claude 3.5 Sonnet and OpenAI's GPT-4o in Copilot Chat. You switch models from the model picker in the chat panel, and you can change it per conversation."
  - question: "Who can't use Copilot Free?"
    answer: "Copilot Free is for individual GitHub accounts. If your account gets Copilot through an organization or enterprise, that seat takes precedence. Verified students, teachers, and maintainers of popular open-source projects can still get Copilot Pro at no cost, which is better than Free if you qualify."
  - question: "When should I upgrade to Copilot Pro?"
    answer: "Upgrade if you hit the completion cap before mid-month or regularly run out of chat messages. Copilot Pro costs about $10/month as of December 2024 and removes the free-tier caps. If you only code a few hours a week, Free is often enough."
---

On December 18, 2024, GitHub launched **Copilot Free**, a no-cost tier of GitHub Copilot for VS Code. You get up to **2,000 code completions and 50 chat messages per month** and a choice of **Claude 3.5 Sonnet or GPT-4o** for chat. You don't need a credit card or a trial that converts.

That makes Copilot the default starting point for anyone curious about AI coding. The caps are real, though. Fifty chat messages disappear fast if you use chat the way you use ChatGPT. This guide covers setup and how to make the allowance last a full month.

## Step 1: Check that you're eligible

Copilot Free is tied to a personal GitHub account. Before you set it up:

- **If your employer gives you Copilot** through an organization or enterprise seat, you already have a paid plan and Free doesn't apply.
- **If you're a verified student, teacher, or popular open-source maintainer**, apply for free Copilot Pro instead. It has no monthly caps.
- **Everyone else** with a GitHub account can use Free.

If you don't have a GitHub account, create one at github.com first. It takes two minutes.

## Step 2: Install VS Code and the Copilot extension

1. Install or update **Visual Studio Code** to the latest version. Copilot Free relies on recent Copilot features, so an outdated editor can cause sign-in or model-picker problems.
2. Open the Extensions view (`Ctrl+Shift+X`, or `Cmd+Shift+X` on Mac).
3. Search for **GitHub Copilot** and install it. Copilot Chat installs alongside it.
4. Reload VS Code if prompted.

You'll see a Copilot icon in the status bar and a chat icon in the sidebar.

## Step 3: Sign in and activate Free

1. Click the Copilot icon in the status bar, or open the Copilot Chat panel.
2. Choose the option to **sign in to use Copilot** and authorize VS Code with your GitHub account in the browser.
3. If your account has no Copilot plan, VS Code offers to enable **Copilot Free**. Accept it.

You can also check your plan at **github.com → Settings → Copilot**. That page shows whether you're on Free and lets you change settings like suggestion matching against public code.

**Tip:** Open the Copilot status menu at any point to see how much of your monthly allowance you've used. Check it once a week so you know your pace before you hit the wall.

## Step 4: Pick your chat model

In the Copilot Chat panel, open the model picker and choose:

- **Claude 3.5 Sonnet:** strong at reading larger chunks of code, explaining unfamiliar codebases, and producing careful multi-step changes.
- **GPT-4o:** fast, good at short questions, quick snippets, and general programming knowledge.

Neither model wins outright. Many developers prefer Claude for refactors and explanations and GPT-4o for quick lookups. Our [Claude 3.5 Sonnet vs GPT-4o comparison](/compare/claude-3.5-sonnet-vs-gpt-4o-2024-which-model-should-you-use-day-to-day/) goes deeper on where each one is stronger. With only 50 messages, pick the model that gets it right the first time for your kind of work. Retries cost messages.

## Step 5: Stop wasting completions

The 2,000-completion cap works out to roughly 90–100 per working day. Inline suggestions fire constantly, so you can burn completions on files where you don't want help.

Turn Copilot off for file types where it adds little. Open **Settings (JSON)** and add:

```json
"github.copilot.enable": {
  "*": true,
  "markdown": false,
  "plaintext": false,
  "yaml": false
}
```

Adjust the list to your work. If you write docs in Markdown and want help there, leave it on and switch off something else.

Other habits that save completions:

- **Disable Copilot for scratch files** or large generated files.
- **Write a clear comment or function signature first.** A specific prompt gets a usable suggestion on the first try instead of three rejected ones.
- **Use the status bar toggle** to pause Copilot when you're doing mechanical edits like renaming variables or reformatting.

## Step 6: Make 50 chat messages count

Fifty messages a month is about two or three a working day. Chat is the feature you'll run out of first, so be deliberate.

**Give context up front.** Use `#file` to attach the relevant file, or `@workspace` to let Copilot search your project. A question with context gets answered once, while a vague one turns into four back-and-forth messages.

**Use slash commands.** They're specific and usually produce better first answers:

- `/explain` for unfamiliar code
- `/fix` for a highlighted error
- `/tests` to generate unit tests for a selection
- `/doc` to add documentation comments

Our [Copilot Chat guide](/tutorials/how-to-use-github-copilot-chat-in-vs-code-2024-slash-commands-@workspace-and-real-workflows/) covers these commands and `@workspace` in detail.

**Batch your questions.** Instead of three messages ("What does this do?", "Is there a bug?", "How would you test it?"), send one: "Explain this function, point out any bugs, and suggest two unit tests."

**Use inline chat for small edits.** Press `Ctrl+I` (`Cmd+I` on Mac) in the editor to ask for a targeted change in place. It keeps requests small and focused.

## Step 7: Try Copilot Edits for multi-file changes

Copilot Free includes **Copilot Edits**, which applies changes across several files from one instruction. Open it from the Copilot Chat menu, add the files you want changed to the working set, and describe the change, for example: "Rename the `userId` field to `accountId` across these files and update the tests."

Review every diff before accepting. Edits is powerful but can touch more than you intended. Plan your monthly budget as if each Edits request draws on your chat allowance, and save Edits for changes that would take real time by hand.

## Common pitfalls

- **Signed in with the wrong account.** If you have a work and a personal GitHub account, VS Code may sign in with the one that has an org seat, or none. Check the Accounts menu in the lower-left corner.
- **Hitting the cap mid-sprint.** Check usage weekly. If you're past half by day 10, either cut back on chat or plan to upgrade.
- **Treating suggestions as correct.** Copilot completions compile more often than they're right. Read them, especially around auth, input validation, and anything that touches money.
- **Expecting Free to match a full AI IDE.** Copilot Free is a capable assistant inside VS Code, not a replacement for editors built around AI, like Cursor or Windsurf.

## When to upgrade (or look elsewhere)

**Upgrade to Copilot Pro** (about $10/month as of December 2024) if you code most days and keep hitting the caps. Pro removes the free-tier limits. Our [Copilot review](/github-copilot-review-one-year-later-2024/) covers what the paid plan is like day to day.

**Look at alternatives** if cost is the main concern:

- Codeium's free individual plan has been generous with completions (see our [Codeium vs Tabnine comparison](/compare/codeium-vs-tabnine-2024-which-ai-coding-assistant-should-you-use/)).
- Cursor's free tier has caps similar to Copilot Free.
- A [fully local setup with Ollama and Continue](/tutorials/build-a-local-ai-coding-assistant-with-ollama-and-continue-2024/) costs nothing per month once you have capable hardware, though quality trails the frontier models.

## The bottom line

Copilot Free is the easiest way to try an AI coding assistant without paying anything. Setup takes five minutes, and access to both Claude 3.5 Sonnet and GPT-4o is generous for a free tier.

The key is managing the caps. Turn off completions where you don't need them, front-load context in chat, batch your questions, and save Copilot Edits for changes that are worth it. Do that and the free allowance covers a hobbyist or part-time developer for the whole month. If it doesn't, that's a sign Pro will pay for itself.
