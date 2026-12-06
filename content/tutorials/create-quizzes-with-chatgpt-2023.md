---
title: "How to Create Quizzes and Practice Tests with ChatGPT (2023)"
slug: "create-quizzes-with-chatgpt-2023"
description: "Use ChatGPT to draft quiz questions, answer keys, and distractors from your own material, plus the checks that stop wrong answers reaching students."
date: 2023-01-31
updated: 2026-10-08
categories: ["Tutorials"]
tags: ["chatgpt", "quizzes", "teachers", "education", "assessment", "prompt-templates"]
affiliate_disclosure: true
faqs:
  - question: "Can ChatGPT write accurate quiz questions on its own?"
    answer: "Not reliably. It writes well-formed questions quickly, but it can state wrong facts with full confidence and occasionally marks the wrong option as correct. Give it the source text you teach from and check every answer key line before a quiz goes out."
  - question: "Can ChatGPT create a Google Form or Kahoot directly?"
    answer: "No. As of January 2023 ChatGPT only produces text in the chat window. You can ask it to format questions so they are easy to paste into Google Forms, or as a table you copy into a spreadsheet for platforms that support imports."
  - question: "Is it fair to students to use AI-written quiz questions?"
    answer: "It is fair if you treat ChatGPT as a drafting tool and stay responsible for what the quiz tests. Review each question for accuracy, reading level, and alignment with what you actually taught. Students care about whether a quiz is clear and fair, not who typed the first draft."
---

Writing a good quiz takes longer than most people expect. The questions are the easy part. The hard part is writing plausible wrong answers, keeping the reading level consistent, and making three versions so students in the same room are not comparing answers.

ChatGPT, OpenAI's free chatbot that launched at the end of November, turns out to be very good at this kind of structured drafting. It is also wrong often enough that you cannot hand it the job and walk away. This guide shows a workflow that keeps the speed and catches the mistakes.

If you have not tried the tool yet, our explainer on [what ChatGPT is and how it works](/what-is-chatgpt-everything-you-need-to-know-2023/) covers the basics in a few minutes.

## Before You Start: What ChatGPT Can and Can't Do Here

A few limits shape the whole workflow:

- **It has no access to your materials.** It can't read your textbook, slides, or files. You have to paste the source text into the chat.
- **Its knowledge stops in 2021**, and it does not browse the web. Anything recent, local, or curriculum-specific has to come from you.
- **It can run out of room.** Long answers sometimes stop mid-sentence. Type "continue" and it will usually pick up where it stopped.
- **It is busy.** The free preview often shows an "at capacity" message at peak times. Draft quizzes the evening before, not five minutes before class.

None of these are dealbreakers. They just mean you supply the facts and ChatGPT supplies the formatting and variety.

## Step 1: Paste Your Source Material

The single biggest improvement you can make is to ground the quiz in your own content. Copy the section of notes, the reading passage, or the textbook excerpt you taught from, and paste it at the top of your message.

Keep it to a focused chunk, around a few pages of text. If you paste an entire unit, ChatGPT tends to skim and drift back to its general knowledge, which is exactly where errors creep in.

A simple opener:

> Below is the reading my 8th-grade science class completed on the water cycle. Use ONLY this text for the questions that follow. If something isn't covered in the text, don't ask about it.
>
> [paste text]

That last instruction does real work. Without it, ChatGPT will cheerfully add questions about topics you never covered.

## Step 2: Specify the Quiz Exactly

Vague prompts get generic quizzes. Spell out the format the way you would for a student teacher:

> Write a 10-question quiz based on the text above.
> - 6 multiple-choice questions with 4 options each (A-D)
> - 2 true/false questions
> - 2 short-answer questions that need 1-2 sentences
> - Reading level: 8th grade
> - Mix recall questions with questions that ask students to apply an idea
> - Put the answer key at the end, not next to each question

Asking for the answer key at the end matters more than it sounds. It makes the quiz copy-ready, and it makes the key easy to check line by line.

## Step 3: Fix the Wrong Answers (Distractors)

Weak distractors are the most common problem with AI-written multiple choice. ChatGPT likes options that are obviously silly, or options that are all the same length except the correct one, which is always the longest and most detailed. Students learn that pattern fast.

Follow up with:

> Rewrite the wrong options for questions 1-6. Each wrong option should reflect a common student misconception about the topic, be similar in length to the correct answer, and be clearly wrong to someone who understood the reading.

Then read them yourself. You know which misconceptions your students actually have, and ChatGPT only knows the generic ones.

## Step 4: Check the Answer Key Line by Line

This is the non-negotiable step. Go through every question and confirm:

1. The marked answer is correct according to *your* source text.
2. No other option is also defensibly correct.
3. True/false statements are not "sort of true."
4. The question does not depend on a fact ChatGPT added from outside your text.

The errors to watch for are usually subtle ones: a statistic slightly changed, a date shifted, or a true/false statement that was technically true with a caveat. Math and science calculation questions need extra care, because ChatGPT can show plausible working and still land on the wrong number. Work those problems yourself.

## Step 5: Make Multiple Versions

Once you have one good quiz, versions are fast:

> Create Version B of this quiz. Keep the same questions and the same answer key, but shuffle the question order and the order of the options within each question. Give me the new answer key.

Check the new key against the original. Shuffling is where ChatGPT occasionally mixes up which letter is now correct.

For a genuinely different version (useful for retakes), ask for "new questions covering the same concepts at the same difficulty" and review it as carefully as the first.

## Step 6: Differentiate Without Rewriting Everything

The same quiz rarely fits every student. Try:

> Rewrite this quiz for students reading below grade level. Keep the same concepts and the same number of questions. Use shorter sentences, simpler vocabulary, and avoid double negatives.

Or the other direction:

> Add two challenge questions that ask students to explain *why* using evidence from the text.

This pairs well with the planning workflow in our guide to [writing lesson plans with ChatGPT](/tutorials/how-to-write-lesson-plans-with-chatgpt-2023-a-teachers-step-by-step-guide/), where you can build the exit ticket and the end-of-week quiz from the same objectives.

## Step 7: Format for Your Platform

ChatGPT cannot create a Google Form, Kahoot, or Quizlet set directly. It can format text so pasting is painless:

- **Paper quizzes:** ask for a clean version without the answer key and a separate key below a line.
- **Spreadsheet imports:** ask for a table with columns for Question, Option A-D, Correct Answer, and Time Limit. Many quiz platforms accept a spreadsheet or pasted-text import, so check your tool's import template and ask ChatGPT to match its column order.
- **Flashcards:** ask for "term, definition" pairs, one per line, separated by a tab or comma.

## Prompt Templates You Can Copy

**Quick check for understanding:**
> Using only the text above, write 5 multiple-choice questions that check whether a student understood the main ideas. Avoid trick questions. Answer key at the end.

**Vocabulary quiz:**
> From the text above, pick 8 key vocabulary words. For each, write a fill-in-the-blank sentence that uses the word in context. Give a word bank and an answer key.

**Higher-order questions:**
> Write 3 short-answer questions that ask students to compare, explain a cause, or apply an idea to a new situation. For each, give a model answer and 3 things a full-credit answer should include.

That last one also gives you a quick grading rubric.

## Common Pitfalls

- **Trusting the key.** We will say it again: check every answer.
- **Letting it add outside facts.** Repeat "use only the text above" if you start a new request in the same chat.
- **Accidental give-aways.** Watch for questions where one option repeats words from the question stem, or where "all of the above" is always correct.
- **Reading level drift.** ChatGPT's default style is adult. State the grade level every time.
- **Privacy.** Do not paste student names, grades, or anything identifying into the chat. OpenAI's preview may use conversations to improve its systems.

## Is It Worth It?

For most teachers, yes, with the caveat that it changes the work rather than removing it. Expect to cut quiz-writing time roughly in half, and expect to spend that saved time on careful checking. The biggest gains come from the tedious parts: distractors, multiple versions, and reformatting for different reading levels.

The biggest risk is an incorrect answer key that marks a right answer wrong. Keep that one check in place and ChatGPT becomes a useful assistant for building quizzes.
