---
title: "How to Build a Document Q&A Chatbot with the OpenAI Assistants API (2023 Guide)"
description: "A hands-on 2023 walkthrough of OpenAI's new Assistants API: upload files, enable retrieval, manage threads and runs, and add function calling in Python."
date: 2023-11-21
updated: 2026-11-14
categories: ["Tutorials"]
tags: ["openai", "assistants-api", "chatbot", "python", "gpt-4-turbo", "developers"]
affiliate_disclosure: true
faqs:
  - question: "What is the OpenAI Assistants API?"
    answer: "It's a beta API OpenAI announced at DevDay in November 2023 for building stateful assistants. Instead of resending the whole conversation on every request, you create an assistant, store conversations in threads, and trigger runs. OpenAI handles conversation storage and built-in tools like retrieval and code interpreter."
  - question: "How is it different from the Chat Completions API?"
    answer: "Chat Completions is stateless: you send the full message history every time and manage storage yourself. The Assistants API stores threads server-side and adds hosted tools, which saves plumbing but gives you less control over what goes into the context window and what each request costs."
  - question: "Is the Assistants API the same as GPTs?"
    answer: "They're related but aimed at different people. GPTs are built inside ChatGPT with no code and used by ChatGPT users. The Assistants API is for developers who want similar capabilities inside their own app, website, or internal tool."
  - question: "How much does it cost to run?"
    answer: "You pay normal per-token model prices plus fees for some tools. As of November 2023, retrieval storage and code interpreter sessions carry separate charges on top of tokens. Because threads can grow long, token costs per message can rise over a conversation, so monitor usage early."
---

At DevDay on November 6, OpenAI announced the Assistants API, a beta that takes on the most tedious parts of building a chatbot: storing conversation history, chunking documents for retrieval, and running code. Two weeks in, it's clear the API is useful and also a bit rough. This guide walks through building a working document Q&A bot, the kind that answers questions about your employee handbook or product docs, and points out where the beta still has gaps.

You'll need Python 3.8+, an OpenAI API key with billing set up, and a document to test with (a PDF or text file works).

## How the Assistants API is structured

There are four objects to understand before writing code:

- **Assistant**: the configuration. It holds the model, the instructions (system prompt), the tools, and any attached files.
- **Thread**: one conversation. OpenAI stores the messages server-side, so you don't resend history.
- **Message**: a single user or assistant turn inside a thread.
- **Run**: the act of the assistant processing a thread. You create a run, it moves through statuses (`queued`, `in_progress`, `completed`, and so on), and you check back for the result.

The mental shift from the Chat Completions API is that responses aren't returned directly. You start a run and poll it.

## Step 1: Install the updated SDK

The Assistants endpoints live in the new v1 Python library released alongside DevDay. If you have an older version, upgrade. The import style changed:

```bash
pip install --upgrade openai
```

```python
from openai import OpenAI
client = OpenAI()  # reads OPENAI_API_KEY from your environment
```

Code written for the old `openai.ChatCompletion.create()` style won't work with v1 unchanged, so check any existing scripts before upgrading a shared environment.

## Step 2: Upload your document

Files used by assistants are uploaded with the `assistants` purpose:

```python
file = client.files.create(
    file=open("employee-handbook.pdf", "rb"),
    purpose="assistants"
)
```

Keep the returned `file.id`. At launch there are limits on how many files an assistant can hold and how large each can be, so for a large document set, consolidate where you can.

## Step 3: Create the assistant with retrieval enabled

```python
assistant = client.beta.assistants.create(
    name="Handbook Helper",
    instructions=(
        "You answer employee questions using only the attached handbook. "
        "If the handbook doesn't cover the question, say so and suggest "
        "contacting HR. Quote the relevant section when possible."
    ),
    model="gpt-4-1106-preview",
    tools=[{"type": "retrieval"}],
    file_ids=[file.id]
)
```

The `retrieval` tool is what makes this a document bot. OpenAI chunks and indexes the file and decides when to search it. You don't manage embeddings or a vector database yourself.

The instructions matter more than they look. "Only the attached handbook" and an explicit fallback ("say so and suggest contacting HR") cut down on the model making up policy. If you've built support macros or system prompts before, the same discipline applies. See our guide to [writing customer support macros with ChatGPT](/tutorials/how-to-write-customer-support-macros-with-chatgpt-2023-guide/) for prompt patterns that carry over.

**Model choice:** `gpt-4-1106-preview` (GPT-4 Turbo) gives the best answers. `gpt-3.5-turbo-1106` is much cheaper and fine for simple lookups. Our [GPT-4 vs GPT-3.5 comparison](/compare/gpt-4-vs-gpt-3.5-2023-is-chatgpt-plus-worth-20-for-the-new-model/) covers the quality gap. Create the assistant once and reuse its ID; don't create a new one per user.

## Step 4: Create a thread and add a message

Each user conversation gets its own thread:

```python
thread = client.beta.threads.create()

client.beta.threads.messages.create(
    thread_id=thread.id,
    role="user",
    content="How many vacation days do new employees get?"
)
```

In a real app you'd store `thread.id` against the user's session so returning users continue the same conversation.

## Step 5: Start a run and poll for completion

```python
import time

run = client.beta.threads.runs.create(
    thread_id=thread.id,
    assistant_id=assistant.id
)

while run.status in ("queued", "in_progress"):
    time.sleep(1)
    run = client.beta.threads.runs.retrieve(
        thread_id=thread.id,
        run_id=run.id
    )

print(run.status)
```

Handle every terminal status, not just `completed`. Runs can also end as `failed`, `cancelled`, or `expired`, and they can pause at `requires_action` (see Step 7). In the current beta there's no streaming, so users see nothing until the run finishes. Add a typing indicator in your UI; retrieval-backed answers can take several seconds.

## Step 6: Read the response

```python
messages = client.beta.threads.messages.list(thread_id=thread.id)
latest = messages.data[0]  # newest first by default
print(latest.content[0].text.value)
```

When retrieval is used, the text can include annotations pointing to the source file. They appear as markers in the text, with details in `latest.content[0].text.annotations`. Either render them as footnotes or strip them out. Leaving raw markers in front of users looks broken.

## Step 7: Add function calling for live data

A handbook bot gets more useful when it can check things the document can't, like a specific employee's remaining PTO. Add a function tool:

```python
assistant = client.beta.assistants.update(
    assistant.id,
    tools=[
        {"type": "retrieval"},
        {"type": "function", "function": {
            "name": "get_pto_balance",
            "description": "Get remaining PTO days for an employee",
            "parameters": {
                "type": "object",
                "properties": {"employee_id": {"type": "string"}},
                "required": ["employee_id"]
            }
        }}
    ]
)
```

When the model decides to call it, the run pauses with status `requires_action`. Your code executes the function and submits the result:

```python
if run.status == "requires_action":
    calls = run.required_action.submit_tool_outputs.tool_calls
    outputs = []
    for call in calls:
        # look up real data here, validating employee_id first
        outputs.append({"tool_call_id": call.id, "output": '{"days": 12}'})
    run = client.beta.threads.runs.submit_tool_outputs(
        thread_id=thread.id, run_id=run.id, tool_outputs=outputs
    )
```

Then resume polling. Never trust the arguments blindly. The model chooses the `employee_id`, so check that the requesting user is allowed to see that record.

## Tips from the first two weeks

- **Watch your token usage.** Threads keep growing, and in this beta you don't control how much history goes into each run. Long conversations get more expensive per message. Set a sensible cap, or start a fresh thread after a topic change.
- **Test retrieval with awkward questions.** Ask about things that are *almost* in the document. That's where models fill gaps with plausible fiction.
- **Log run IDs.** When a user reports a bad answer, you can retrieve the run and its steps to see whether retrieval was actually used.
- **Keep instructions short and explicit.** Long system prompts with many conditions get followed less reliably than five clear rules.
- **Compare against alternatives.** For pure long-document Q&A without building anything, Claude's large context window is a strong option. See our [Claude 2 vs ChatGPT comparison](/compare/claude-2-vs-chatgpt-2023-which-assistant-handles-real-work-better/).

## Common pitfalls

1. **Creating an assistant on every request.** This clutters your account and wastes time. Create once, store the ID.
2. **Polling too aggressively.** Sub-second loops add load and rate-limit risk without making anything faster. One second is plenty.
3. **Ignoring `requires_action`.** If you add functions but your loop only checks `queued`/`in_progress`, runs will sit waiting until they expire.
4. **Treating the beta as stable.** Endpoint names and behaviors may change. Wrap API calls in your own small module so updates touch one file.
5. **Uploading sensitive files casually.** Uploaded documents are stored with OpenAI. Review what's in them and your organization's data policy first.

## Pricing (approximate, as of November 2023)

You pay standard token rates for the model you choose. GPT-4 Turbo is substantially cheaper per token than the original GPT-4, and GPT-3.5 Turbo is cheaper again. On top of that, OpenAI lists separate charges for retrieval file storage and code interpreter sessions. Check the pricing page before launch, set a monthly usage limit in your account, and watch the usage dashboard for the first week.

## Should you use it?

For internal tools, prototypes, and small-scale document bots, the Assistants API is the fastest route to something working. You skip the vector database, chunking logic, and conversation storage. For high-traffic production apps where latency and cost control matter, the lack of streaming and limited control over context are real drawbacks, and a hand-built Chat Completions plus retrieval setup still has the edge. Start with the Assistants API to validate the idea, and rebuild only if you outgrow it.
