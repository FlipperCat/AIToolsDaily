---
title: "How to Use GitHub Copilot Chat in VS Code (2024): Slash Commands, @workspace, and Real Workflows"
description: "A practical GitHub Copilot Chat guide for VS Code: inline chat, slash commands, @workspace context, fixing errors, writing tests, and common pitfalls."
date: 2024-02-20
updated: 2026-11-30
categories: ["Tutorials"]
tags: ["github copilot", "copilot chat", "vs code", "ai coding assistant", "developer productivity"]
affiliate_disclosure: true
faqs:
  - question: "Is GitHub Copilot Chat included with a Copilot subscription?"
    answer: "Yes. Since Copilot Chat became generally available in late December 2023, it has been included with Copilot Individual and Copilot Business at no extra cost. Verified students, teachers, and maintainers of popular open-source projects can get Copilot free through GitHub's programs."
  - question: "What is the difference between Copilot and Copilot Chat?"
    answer: "Copilot is the inline autocomplete that suggests code as you type. Copilot Chat is a conversational panel where you ask questions, request explanations, generate tests, or ask for fixes. They share a subscription but are separate VS Code extensions, and most people use both."
  - question: "Can Copilot Chat see my whole repository?"
    answer: "Not automatically. By default it sees your open file and any selection. Using @workspace tells it to search the project for relevant files, but it retrieves pieces rather than reading everything, so in large repos you should still point it at specific files with #file."
  - question: "Does Copilot Chat work outside VS Code?"
    answer: "Yes. It is also available in Visual Studio and in JetBrains IDEs, though feature parity lags VS Code. Slash commands and context features covered here appear first in VS Code, so expect some differences elsewhere."
---

GitHub Copilot's autocomplete gets most of the attention, but since **Copilot Chat** became generally available at the end of 2023, the chat side is where much of the practical value lives. It can explain unfamiliar code, propose fixes for errors, write tests, and answer questions about your project without you leaving VS Code.

The catch is that Copilot Chat is only as good as the context you give it. This guide covers the setup, the commands worth memorizing, and the habits that turn it from a novelty into something you use daily.

## Before you start

You need:

- A GitHub account with an active Copilot subscription (Individual or Business), or free access through GitHub's student, teacher, or open-source maintainer programs
- A recent version of VS Code
- Both the **GitHub Copilot** and **GitHub Copilot Chat** extensions

If you're still deciding whether Copilot is the right assistant at all, our [GitHub Copilot vs Amazon CodeWhisperer comparison](/compare/github-copilot-vs-codewhisperer-2023/) and [Codeium review](/reviews/codeium-review-2023/) cover the main alternatives.

## Step 1: Install and sign in

1. Open the Extensions view and search for "GitHub Copilot Chat." Installing it also pulls in the main Copilot extension if you don't have it.
2. Sign in with GitHub when prompted.
3. Look for the chat icon in the Activity Bar. If it's there, you're set.

If the chat icon doesn't appear, update VS Code first. The Chat extension tracks recent VS Code releases closely, and an outdated editor is the most common reason it fails to load.

## Step 2: Learn the three ways to chat

Copilot Chat shows up in three places, and each suits a different job:

- **Chat view (sidebar).** Best for longer conversations: understanding a module, planning a refactor, asking follow-ups. Open it from the Activity Bar.
- **Inline chat.** Press **Ctrl+I** (Cmd+I on macOS) inside the editor. You type a request and Copilot proposes a change right in the file, shown as a diff you can accept or discard. Use this for targeted edits.
- **Quick chat.** A small dropdown at the top of the window for one-off questions you don't want cluttering the sidebar history.

A simple rule: if the answer should become code in this file, use inline chat. If the answer is understanding, use the sidebar.

## Step 3: Use slash commands for common jobs

Type `/` in the chat box to see available commands. The ones worth memorizing:

| Command | What it does | Best used |
|---|---|---|
| `/explain` | Explains the selected code | Reading unfamiliar code or a dense regex |
| `/fix` | Proposes a fix for problems in the selection | After an error or lint warning |
| `/tests` | Generates unit tests for the selection | New functions, legacy code with no coverage |
| `/doc` | Adds documentation comments (inline chat) | Public functions and APIs |
| `/new` | Scaffolds a new project or file structure | Prototypes and boilerplate |
| `/clear` | Starts a fresh conversation | When earlier context is confusing answers |

Exact command availability shifts between extension versions, so treat the `/` menu as the source of truth.

Slash commands mostly save typing, but they also tell Copilot what kind of answer you want. `/tests` with a selection produces better results than "can you write some tests?" because the intent is unambiguous.

## Step 4: Give Copilot the right context

This step matters more than any other. Copilot Chat sees:

- The file you have open
- Whatever you've selected
- Anything you explicitly reference

To widen or narrow that, use these:

- **`@workspace`** asks Copilot to search your project for relevant code. Example: `@workspace where is the user session created?`
- **`#file`** attaches a specific file. Example: `Using #file:auth.ts, explain how token refresh works.`
- **`#selection`** and **`#editor`** make it explicit that you mean the selected code or the visible editor contents.
- **`@vscode`** answers questions about the editor itself, such as settings and commands.
- **`@terminal`** helps with shell commands and terminal output.

Depending on your version, VS Code calls the `@` helpers "agents" or "chat participants." They behave the same way.

A practical pattern: start broad with `@workspace` to find where something lives, then switch to `#file` references for the detailed work. `@workspace` retrieves fragments, not whole files, so in a large repo it can miss the one file that matters.

## Step 5: Fix errors faster

Copilot Chat is at its best when there's a concrete error to work from.

1. **Editor errors:** Click the lightbulb on a red squiggle and look for the Copilot fix option, or select the code and run `/fix` in inline chat.
2. **Terminal errors:** When a command fails, select the output and ask `@terminal` what went wrong, or paste the error into the sidebar with the relevant `#file`.
3. **Failing tests:** Paste the failure message and attach both the test file and the code under test. Asking with only one of the two produces guesses.

Always read the diff before accepting. Copilot sometimes "fixes" a type error by loosening a type or wrapping code in a broad try/catch, which removes the symptom without solving the problem.

## Step 6: Generate tests that match your conventions

Out of the box, `/tests` produces reasonable but generic tests. To get tests that look like your team wrote them:

1. Open an existing test file that represents your conventions.
2. Select the function you want tested.
3. Ask: `/tests following the patterns in #file:user.test.ts, including edge cases for empty input and invalid IDs`.

Naming your test framework, mocking style, and specific edge cases usually gets you 70 to 80 percent of the way. Expect to correct assertions, and run the tests before trusting them. Generated tests that pass on the first run sometimes assert the wrong thing.

## Step 7: Write commit messages and docs

Two small features save surprising amounts of time:

- **Commit messages:** In the Source Control view, the sparkle icon in the message box drafts a commit message from your staged changes. Edit it for intent ("why") since Copilot mostly describes "what."
- **Docs:** Select a function, open inline chat, and run `/doc`. Review parameter descriptions carefully, as they're the part most likely to be wrong.

## Prompting tips that work

- **Be specific about output.** "Refactor this to use async/await and keep the public signature unchanged" beats "clean this up."
- **State constraints.** Mention your language version, framework, and anything off-limits ("no new dependencies").
- **Iterate in the same thread.** Follow-ups like "now handle the timeout case" build on prior context.
- **Reset when it drifts.** If answers start referencing code that no longer exists, `/clear` and start over.
- **Ask for options.** "Give me two approaches and the tradeoffs" often surfaces a better design than the first answer.

## Common pitfalls

- **Trusting confident explanations.** `/explain` can sound authoritative while being wrong about edge cases. Verify anything security-relevant.
- **Over-relying on @workspace in big repos.** It's a search, not full comprehension.
- **Accepting large diffs wholesale.** Inline chat can rewrite more than you asked. Review line by line.
- **Pasting secrets.** Don't paste API keys or credentials into chat, even in a private repo.
- **Ignoring company policy.** If you're on Copilot Business, your admin may have policies such as blocking suggestions that match public code. Know what they are.

## Is Copilot Chat worth it?

If you already pay for Copilot, yes. There's no extra cost, and the explain, fix, and test workflows pay off within a week. Compared with pasting code into a general chatbot (see our [GitHub Copilot vs ChatGPT for coding comparison](/compare/github-copilot-vs-chatgpt-coding-2023/)), the main advantage is context: Copilot Chat can see your files and propose edits in place.

It isn't a replacement for understanding your codebase, and it makes confident mistakes. Treat it like a fast, well-read junior pair programmer. Give it clear instructions and good context, then review its work before you merge.
