---
title: "How to Plan a Website with Relume's AI Site Builder (2025): Sitemap to Webflow or Figma"
description: "Step-by-step 2025 guide to Relume's AI site builder: write a strong prompt, refine the sitemap and wireframes, set a style guide, and export to Figma or Webflow."
date: 2025-07-22
updated: 2026-11-04
slug: "relume-ai-site-builder-guide-2025"
categories: ["Tutorials"]
tags: ["relume", "webflow", "figma", "website design", "ai website builder", "wireframing"]
affiliate_disclosure: true
faqs:
  - question: "Does Relume build a finished website for me?"
    answer: "No. Relume generates a sitemap, wireframes, and a style guide using its component library, then hands the structure off to Figma or Webflow. You still do visual design, real copy, images, and final build work in the destination tool. Think of it as a fast planning and scaffolding step, not a one-click site."
  - question: "Do I need Webflow or Figma to use Relume?"
    answer: "You can plan sitemaps and wireframes inside Relume without either. To turn the output into a real design or live site, you'll want Figma for design work or Webflow for building. The export steps rely on Relume's Figma plugin and Webflow app."
  - question: "Is the copy Relume generates good enough to publish?"
    answer: "Treat it as placeholder copy with the right structure. It's useful for showing clients what each section is meant to say, but it's generic. Replace it with real messaging before launch."
  - question: "How is Relume different from Framer AI or Durable?"
    answer: "Framer AI and Durable aim to generate a finished, publishable site from a prompt. Relume focuses on the planning stage: sitemap and wireframes built from production-ready components that designers and developers then refine. It fits agency and freelancer workflows better than DIY site generation."
---

Most website projects lose days at the start: agreeing on which pages exist, what goes
on each page, and in what order. **Relume's AI site builder** compresses that phase. You
describe a business, and it produces a sitemap, then a wireframe for every page assembled
from Relume's component library, then a style guide. When you're happy, you push it into
Figma or Webflow and keep building.

This guide walks through the full workflow as of July 2025, with the prompting habits
and cleanup steps that make the output useful instead of generic.

## Before you start

You'll need:

- A **Relume account** (the free plan is enough to try the workflow)
- **Figma** with the Relume plugin, or **Webflow** with the Relume app, depending on where
  you'll build
- A short brief: who the business serves, what it sells, and the main action you want
  visitors to take

If you want an AI tool that publishes a finished site on its own instead, look at
[Framer AI](/reviews/framer-ai-review-2023-can-you-really-prompt-your-way-to-a-website/)
or [Durable](/reviews/durable-review-2023-can-an-ai-really-build-your-website-in-30-seconds/).
Relume is for people who will design and build the site themselves, or hand it to
someone who will.

## Step 1: Write a prompt with real specifics

Create a new project and describe the company. The quality of everything downstream
depends on this paragraph, so be specific. Compare:

**Weak:** "A website for a dental clinic."

**Strong:** "A family dental clinic in a mid-size suburb with two locations. Services:
checkups, cleanings, orthodontics with clear aligners, emergency appointments. Main goal:
online booking. Secondary: insurance information and new-patient forms. Audience: parents
booking for kids, plus adults who've avoided the dentist and feel anxious about it. Tone:
warm and reassuring, not clinical."

The strong version tells Relume which pages need to exist (services, locations,
insurance, booking), what the conversion goal is, and what tone to write placeholder copy
in. Also set the number of pages you want so it doesn't over- or under-build.

## Step 2: Refine the sitemap

Relume generates a sitemap first: a tree of pages, each with a list of sections such as
hero, features, testimonials, FAQ, and CTA. This is the most valuable output, so spend
time here.

- **Add or remove pages.** AI sitemaps often include a generic "Blog" or "Careers" page
  the client doesn't need, and miss a specific one they do (like "Insurance & Payment").
- **Reorder sections** so the page tells a story: problem, solution, proof, action.
- **Regenerate individual sections** instead of the whole sitemap when one part is off.
  You can prompt a single page or section with more specific instructions.
- **Share the sitemap with the client or team** before going further. Agreeing on structure
  now is far cheaper than redesigning wireframes later.

## Step 3: Review and adjust the wireframes

Once the sitemap is approved, Relume turns each section into a wireframe built from its
component library. Every section is a real, responsive component rather than a sketch.

For each page:

1. **Swap components** that don't fit. Each section has alternative layouts; cycle through
   them until the structure matches the content you'll actually have. A testimonial
   carousel is pointless if the client has two reviews.
2. **Edit the copy** directly. Relume writes placeholder copy in your requested tone.
   Keep it if it helps communicate intent, but mark it as draft.
3. **Watch for repetition.** AI wireframes tend to stack similar feature-grid sections.
   Cut duplicates and vary layouts so the page has rhythm.
4. **Check the mobile view.** Components are responsive, but some layouts, such as wide
   tables or dense grids, need a different choice on small screens.

## Step 4: Generate a style guide

The style guide step applies typography, colors, and visual style to the wireframes.
You can describe the look you want or pick from generated options, then adjust fonts and
the color palette.

Keep this step light. It's meant to give the export a sensible starting point, not to
replace a designer's work. If the client already has brand guidelines, enter their
fonts and colors here so the export matches from day one.

## Step 5: Export to Figma or Webflow

This is where Relume earns its place in a real workflow.

**To Figma:** open the Relume plugin in a Figma file and import the project. Pages arrive
as frames built from Relume's Figma components, with your copy and style guide applied.
Designers can then do the high-fidelity work: imagery, illustration, spacing tweaks,
and brand details.

**To Webflow:** use the Relume app inside the Webflow Designer to bring pages into a
site. The components come in with Relume's class naming, which follows the Client-First
convention. If you're new to Client-First, read up on it before you start restyling,
or you'll end up fighting the class structure.

Either way, the output is a scaffold. You get a structured, responsive starting point
instead of a blank canvas, which is the point.

## Step 6: Finish the build in your design tool

What's left is the work that should be human:

- **Real copy** written from client interviews, not AI placeholders
- **Photography and imagery** that show the actual business
- **Brand-level visual design** beyond what the style guide sets up
- **Interactions, CMS setup, forms, and integrations** in Webflow or your development stack
- **SEO basics** such as page titles, meta descriptions, and headings

For a broader look at which AI builders handle more of this end-to-end, see our roundup
of [the best AI website builders](/best-ai-website-builders-2024-build-sites-without-coding/).

## Pricing note

As of July 2025, Relume offers a free plan with limited AI site builder usage, plus paid
plans that start roughly in the $30s per month when billed annually, with team tiers
above that. Paid plans unlock more projects, full component library access, and the
export workflows. Check Relume's pricing page for current terms.

## Tips for better results

- **Paste in a real client brief.** Discovery notes, call transcripts, or an existing
  site's page list give the AI much better material than a one-liner.
- **Lock structure before style.** Agree on the sitemap with stakeholders first, then
  wireframes, then style.
- **Use Relume to present options.** Generating two sitemap directions in minutes is a
  great way to run a structure conversation with a client.
- **Name your conversion goal in the prompt.** Relume places CTAs more sensibly when it
  knows what action matters.

## Common pitfalls

- **Treating placeholder copy as final.** It reads fine in a wireframe review and badly on
  a live site. Clients will sometimes try to ship it; push back.
- **Too many sections per page.** AI tends to add rather than cut. A shorter page with a
  clear argument usually converts better.
- **Ignoring Client-First in Webflow.** Renaming or restyling classes ad hoc creates a
  mess that's hard to maintain.
- **Skipping the mobile check.** Responsive components still need content-aware choices.
- **Expecting a finished design.** Relume's output looks like a polished wireframe
  because that's what it is. Budget time for visual design.

## Is it worth adding to your workflow?

If you plan or build websites for clients, Relume can turn the first several days of a
project into an afternoon: a sitemap you can share, wireframes made of real components,
and a clean handoff into Figma or Webflow. It won't write your client's messaging or
design their brand, and it isn't meant to.

For freelancers and agencies already working in Webflow or Figma, it's one of the more
practical uses of AI in web design today. For a solo business owner who just wants a site
live this week, an all-in-one generator like the ones covered in our
[Framer AI tutorial](/tutorials/how-to-build-a-website-with-framer-ai-2023-from-prompt-to-published-site/)
is the faster path.
