---
title: "How to Turn a Sketch Into a Working Prototype With tldraw Make Real (2023)"
description: "Step-by-step guide to tldraw Make Real: draw a UI, generate working HTML with GPT-4 Vision, iterate with annotations, and keep API costs under control."
date: 2023-11-29
updated: 2026-05-14
categories: ["Tutorials"]
tags: ["tldraw", "make-real", "gpt-4-vision", "prototyping", "ui-design", "no-code"]
affiliate_disclosure: true
faqs:
  - question: "Is tldraw Make Real free?"
    answer: "The tldraw canvas and the Make Real demo are free to use, but every generation calls OpenAI's GPT-4 with vision model using your own API key, so you pay OpenAI per request. Typical generations cost cents rather than dollars as of November 2023, but long iteration sessions add up."
  - question: "Do I need a ChatGPT Plus subscription to use Make Real?"
    answer: "No. ChatGPT Plus and the OpenAI API are billed separately. Make Real needs an API key from an OpenAI developer account with billing set up and access to the GPT-4 vision preview model."
  - question: "Can I use Make Real output in production?"
    answer: "Treat it as a prototype. The output is a single HTML file with inline styles and scripts, which is great for testing an idea or showing a stakeholder, but it usually needs restructuring, accessibility work, and a real data layer before it belongs in a product."
---

A few weeks after OpenAI opened up GPT-4 with vision to developers at DevDay, the team behind the open-source whiteboard tldraw shipped a small experiment called **Make Real**. You sketch an interface on the canvas, click one button, and a working HTML page appears next to your drawing. Buttons click. Inputs accept text. Simple apps actually run.

It spread fast because the gap between "napkin sketch" and "something I can click on" usually takes hours. Here it takes about thirty seconds. This guide walks through setup, how to draw so the model understands you, the annotate-and-regenerate loop that makes the tool useful, and the pitfalls we hit after a week of daily use.

If you want background on what the underlying model can and can't see, our [ChatGPT vision guide](/tutorials/chatgpt-vision-guide-2023/) covers the same capability from the chat side.

## What you'll need

- A modern desktop browser (a mouse or stylus helps, but a trackpad works)
- An **OpenAI API account** with billing enabled and access to the GPT-4 vision preview model
- An API key you're comfortable pasting into a web demo (more on that below)
- 20 minutes

Make Real is an experiment, not a commercial product. There's no account, no plan, and no support desk. That's part of its charm and part of its risk.

## Step 1: Create a dedicated API key with a spending limit

Before you open the demo, go to your OpenAI platform dashboard and:

1. Create a **new API key** just for Make Real. Name it something obvious so you can revoke it later.
2. Set a **monthly usage limit** on your account. A low cap is plenty for experimenting.
3. Confirm your account can call the vision preview model. Lower usage tiers had tight daily request limits on the preview model at launch, so don't be surprised if you hit a ceiling during a long session.

The demo states that your key stays in your browser, and the code is public. Even so, a separate, capped key is basic hygiene for any tool that asks for one. If something goes wrong, you revoke a single key instead of rotating everything.

## Step 2: Open the demo and add your key

Head to the Make Real demo from tldraw's site. You'll see the standard tldraw canvas with an extra input for your API key and a **Make Real** button. Paste the key and you're ready.

If you'd rather not paste a key into a hosted page at all, tldraw published an open-source starter project on GitHub. You can clone it, run it locally, and even edit the system prompt the app sends to the model. That's the better route for teams or anyone who wants to customize output (for example, forcing a particular CSS framework or component style).

## Step 3: Sketch the interface

Draw the UI the way you'd sketch it for a colleague. The model reads your drawing as an image, so clarity matters more than polish.

What works well:

- **Boxes with labels.** A rectangle with "Search" written inside reads as a button. A long thin rectangle reads as an input.
- **Real text over squiggles.** Use tldraw's text tool for headings, button labels, and placeholder copy. The model reads typed text far more reliably than handwriting.
- **Notes for behavior.** Add a sticky note beside the sketch: "Clicking Add puts the input text into the list below." Behavior is invisible in a static drawing, so say it.
- **One screen at a time.** A single view with a clear purpose generates much better than a five-screen flow.

A good first test is a to-do list, a tip calculator, or a pricing page with a monthly/annual toggle. These have obvious behavior and are easy to judge.

## Step 4: Select everything and click Make Real

Select the sketch **and** your notes, then click **Make Real**. Behind the scenes, the app captures your selection as an image, sends it to GPT-4 with vision along with a prompt asking for a single self-contained HTML file, and drops the result onto the canvas as a live, interactive frame.

Generation usually takes somewhere between several seconds and a minute, depending on complexity and API load. When it finishes, click into the frame and try it. You'll often find the layout is right and most behavior works, with one or two things missing or misread.

## Step 5: Iterate by annotating the result

This is the part that makes Make Real more than a party trick. Instead of rewriting a prompt, you mark up the output:

1. Draw an arrow pointing at the problem in the generated frame.
2. Add a note: "This should be a dropdown, not three buttons" or "Make the total update as I type."
3. Select the generated frame plus your annotations and click **Make Real** again.

The app sends the new image along with the previous HTML, so the model edits rather than starting over. Two or three rounds is typically enough to get a clean, working prototype of a simple screen.

You can also paste in a screenshot of an existing site or app, sketch changes on top, and generate a version with your edits. That's a fast way to explore redesign ideas without opening a design tool.

## Step 6: Get the code out

The output is plain HTML, usually with Tailwind loaded from a CDN and inline JavaScript. On the hosted demo, use the options on the generated frame to copy or open the result. If you're running the starter kit locally, you control the code path and can save output wherever you like.

Once you have the file:

- Open it in a code editor and skim it before sharing. It's readable, but it's one big file.
- Drop it into a CodePen or a static host if you need a shareable link for feedback.
- If the prototype graduates to a real project, rebuild it properly. Use the generated version as a spec, not a foundation.

## Tips for better results

- **Write the behavior down.** Most failures we saw were missing interactions, not bad layout. A one-line note fixes most of them.
- **Use color sparingly but intentionally.** A red box labeled "Error state" communicates more than a description of red text.
- **Name the data.** "Show 5 sample products with names and prices" beats an empty grid.
- **Keep scope small.** Make Real shines on single screens and widgets. Ask for a full SaaS dashboard and you'll get something that looks right and does very little.
- **Mention constraints.** "Mobile layout, 375px wide" or "No external images" steers the output.

## Common pitfalls

**Runaway costs during iteration.** Every click sends an image plus, on later rounds, the previous HTML. Long sessions with big outputs cost more than you'd guess. Your spending cap from Step 1 is the safety net.

**Fake functionality.** The model sometimes produces buttons that look wired up but only log to the console, or charts filled with hardcoded numbers. Click everything before you show it to anyone.

**No persistence or backend.** Data lives in the page. Refresh and it's gone unless the model happened to use local storage. Don't promise a stakeholder a working app.

**Accessibility gaps.** Generated markup often skips labels, focus states, and semantic structure. Fine for a sketch, not fine for production.

**Rate limits.** The vision model was a preview at launch with modest limits on lower API tiers. If requests start failing mid-session, wait or check your usage tier rather than assuming the app is broken.

## Where Make Real fits

Make Real isn't a replacement for a design tool or a front-end developer. It's a way to answer "would this interaction feel right?" in minutes instead of a day. Product managers can turn a whiteboard idea into something clickable for a kickoff meeting. Designers can test a micro-interaction before committing to it. Developers can get a throwaway scaffold for a widget they'd otherwise hand-code.

If you need a more structured path from idea to mockup, a dedicated tool like [Uizard](/reviews/uizard-review-2023/) gives you multi-screen projects and team features. If the goal is a published marketing site rather than an app prototype, [building with Framer AI](/tutorials/build-a-website-with-framer-ai-2023/) is the better fit.

## Bottom line

tldraw Make Real is the clearest demonstration so far of what multimodal models change about prototyping: the sketch becomes the spec. It's rough, it costs a little per click, and its output belongs in a sandbox, not a codebase. But for turning a whiteboard idea into something you can click on before lunch, it's one of the most useful experiments to come out of this year's AI wave. Set a spending limit, keep your screens small, and annotate rather than re-prompt.
