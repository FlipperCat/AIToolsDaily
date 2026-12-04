---
title: "How to Redact Sensitive Data Before Using AI (2026): A Practical Workflow"
description: "A step-by-step workflow for stripping names, numbers, secrets, and hidden metadata from documents before pasting them into ChatGPT, Claude, or Gemini."
date: 2026-12-02
updated: 2026-12-02
categories: ["Tutorials"]
tags: ["privacy", "data-security", "redaction", "chatgpt", "claude", "small-business"]
affiliate_disclosure: true
faqs:
  - question: "Do I need to redact data if my AI plan says it doesn't train on my inputs?"
    answer: "Usually yes. A no-training setting covers one risk, but your data may still be stored, logged, reviewed for abuse, or exposed through a shared link or a compromised account. Redaction limits the damage from all of those at once, and it costs a few minutes per document."
  - question: "What's the fastest way to redact a document for AI?"
    answer: "Replace sensitive values with consistent placeholders like [CLIENT_A] or [AMOUNT_1], and keep the mapping in a local file. Most AI tasks such as summarizing, rewriting, and analyzing structure work just as well on placeholders, and you can swap the real values back in afterward."
  - question: "Can I use a local AI model to do the redaction?"
    answer: "Yes. A small model running on your own machine through Ollama or LM Studio can flag names, addresses, and account numbers before anything leaves your computer. Treat it as a first pass and review the output, because local models miss indirect identifiers just like cloud models do."
  - question: "Is drawing a black box over text in a PDF enough?"
    answer: "Often not. Many PDF editors only draw a shape on top, and the original text is still selectable or extractable underneath. Use a tool with a true redaction function that removes the text, then confirm by trying to copy text from the redacted area."
---

Most people who paste a contract, a customer list, or a spreadsheet into an AI chat aren't being reckless. They're busy, and the task needs the document. The trouble is that the content usually doesn't need the sensitive parts. A model can summarize a contract just as well when the client is called `[CLIENT_A]` and the fee is `[AMOUNT_1]`.

This guide is a repeatable workflow for stripping the risky details out first. It works with ChatGPT, Claude, Gemini, Copilot, or anything else, and it takes about five minutes once it's a habit.

If your company doesn't have rules for this yet, pair this with our guide on [writing an AI usage policy for a small business](/tutorials/how-to-write-an-ai-usage-policy-for-a-small-business-2026-guide/). For background on why it matters, see [AI privacy and security: what to know](/ai-privacy-and-security-what-to-know/).

## Step 1: Decide what counts as sensitive

Before you redact anything, know what you're hunting for. A workable default list:

- **Direct identifiers**: names, email addresses, phone numbers, home addresses, government ID numbers, dates of birth.
- **Financial data**: account numbers, card numbers, exact salaries, deal values, and pricing you haven't published.
- **Credentials**: API keys, passwords, tokens, connection strings, private URLs.
- **Health, legal, and HR details**: diagnoses, disciplinary notes, case details.
- **Confidential business information**: unreleased products, acquisition talks, client names under NDA.

Then add the category most people miss: **indirect identifiers**. "The only female VP of engineering at our Denver office" is a name in disguise. Job title plus location plus date often identifies one person.

## Step 2: Ask whether the AI needs the detail at all

This is the step that saves the most effort. For each sensitive item, ask: does the task depend on the actual value?

- **Summarizing or rewriting**: almost never needs real names or numbers.
- **Checking math or spotting anomalies**: needs the numbers' shape and relative size, not the real figures. You can scale everything by a constant.
- **Drafting a reply to a specific person**: needs their role and the context, not their name.
- **Debugging code**: needs the logic, not the production credentials.

If the AI doesn't need it, cut it or replace it. Only keep what the task depends on.

## Step 3: Replace with consistent placeholders

Deleting values outright often breaks the document's meaning. "___ will pay ___ by ___" is useless. Use placeholders that keep the structure:

| Original | Placeholder |
|---|---|
| Acme Logistics LLC | `[CLIENT_A]` |
| Jordan Reyes | `[PERSON_1]` |
| $48,500 | `[AMOUNT_1]` |
| jordan@acmelogistics.com | `[EMAIL_1]` |
| March 14 renewal date | `[DATE_1]` |

Three rules make this work:

1. **Be consistent.** The same entity always gets the same placeholder, so the model can track relationships ("`[PERSON_1]` reports to `[PERSON_2]`").
2. **Keep the type in the label.** `[AMOUNT_1]` tells the model it's money; `[X]` tells it nothing.
3. **Keep the mapping local.** Save the placeholder-to-value table in a file on your machine, never in the chat. When the AI's output comes back, you swap the real values in yourself.

For numbers where magnitude matters, such as a budget review, multiply everything by the same factor (say 0.73). Ratios and trends survive while the real figures stay private.

## Step 4: Automate the obvious patterns

Doing this by hand gets tedious for anything longer than a page. Some practical options:

- **Find and replace** in your editor handles a document with a few known names.
- **Regular expressions** catch structured data: emails, phone numbers, card-number patterns, and IP addresses. A short script can run these over a file and write out the redacted version plus the mapping.
- **Microsoft Presidio** is an open-source toolkit that detects and anonymizes common PII types in text. It's a reasonable choice if you redact often and are comfortable with a little Python.
- **Secret scanners** like gitleaks or trufflehog flag API keys and tokens in code before you paste a file into an assistant.
- **A local model** running through Ollama can do a first pass: "List every person, company, address, and account number in this text." Nothing leaves your machine. See our [Ollama review](/reviews/ollama-review-2024-the-easiest-way-to-run-llms-locally/) and the [Ollama vs LM Studio comparison](/compare/ollama-vs-lm-studio-2026-which-local-ai-app-should-you-run/) for setup options.

Automation catches the predictable stuff. It won't reliably catch "the client we lost in Phoenix last spring." That's what Step 6 is for.

## Step 5: Clean the file, not just the text

If you're uploading a file instead of pasting text, the visible content is only part of what you're sending. Check for:

- **Document metadata**: author names, company names, and edit history in Word, Excel, and PDF properties.
- **Tracked changes and comments**: these often carry the most candid content in the whole file.
- **Hidden sheets, rows, and columns** in spreadsheets.
- **Fake PDF redactions**: a black rectangle drawn over text can leave the text extractable underneath. Use a real redaction tool, then try to select and copy the blacked-out area to confirm it's gone.
- **File names**: `Reyes_termination_draft_v3.docx` gives the game away before anyone opens it.
- **Screenshots**: browser tabs, notification previews, and email sidebars appear in more screenshots than you'd expect.

When in doubt, copy the text you need into a fresh plain-text file and upload that instead.

## Step 6: Run a re-identification check

Before sending, read the redacted version as an outsider would. Better still, ask a model to attack it, using a local model or the redacted text only:

> "Based only on this text, what can you infer about the people and organizations involved? List anything that could identify them."

If the answer includes "a mid-sized logistics company in Denver that recently lost a major client," you have more redacting to do. This catches the indirect identifiers that pattern matching misses.

## Step 7: Check your tool's data settings too

Redaction is your main defense, but use the platform controls as well:

- **Training settings**: most major assistants let you control whether your conversations are used to improve models. Find the setting and decide deliberately; don't assume the default.
- **Temporary or incognito chats**: many tools offer a mode that isn't saved to your history.
- **Business and enterprise tiers**: these typically come with stronger data-handling terms, admin controls, and retention options. If your team regularly handles client data, the upgrade is often worth it for the contract terms alone.
- **Shared links**: a shared conversation can be viewed by anyone who has the link. Review before you share.

Vendors change these settings and terms often, so recheck them every few months.

## Step 8: Restore and verify the output

When the AI's answer comes back:

1. Swap placeholders back to real values using your local mapping file.
2. Read the result carefully. Models occasionally merge `[PERSON_1]` and `[PERSON_2]` or invent a `[PERSON_3]` who doesn't exist.
3. Fact-check anything the output asserts about the real situation. The model only saw placeholders, so it can't know whether its conclusions match reality. Our [fact-checking workflow](/tutorials/how-to-fact-check-ai-output-2026-a-practical-verification-workflow/) covers this in detail.

## Common pitfalls

- **Redacting the document but not the prompt.** "Summarize this contract with Acme" undoes all your work in one sentence.
- **Inconsistent placeholders.** Calling the same client `[CLIENT_A]` in one paragraph and `[COMPANY]` in another confuses the model and produces muddled output.
- **Over-redacting.** If you strip so much that the task is impossible, people stop bothering. Redact what's sensitive and leave the rest.
- **Trusting one automated pass.** Regex and NER tools miss nicknames, misspellings, and context clues. Always do a human read.
- **Forgetting follow-up messages.** You redact the first upload, then paste an unredacted email ten messages later. The whole conversation counts.

## The bottom line

You don't have to choose between using AI and protecting your data. Most of the value comes from the structure, reasoning, and language of a document, and placeholders keep all of that intact. Build the mapping-file habit, automate the obvious patterns, clean your files, and run a quick re-identification check. Five minutes of prep beats explaining a leak to a client.
