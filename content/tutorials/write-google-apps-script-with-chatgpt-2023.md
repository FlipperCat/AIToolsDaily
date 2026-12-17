---
title: "How to Write Google Apps Script with ChatGPT (2023): Automate Sheets and Gmail Without Being a Developer"
description: "Use ChatGPT to write Google Apps Script that automates Sheets, Gmail, and Docs. Step-by-step prompts, a working example, triggers, and common pitfalls."
date: 2023-04-19
updated: 2025-03-11
categories: ["Tutorials"]
tags: ["chatgpt", "google apps script", "google sheets", "automation", "coding"]
affiliate_disclosure: true
faqs:
  - question: "Do I need to know JavaScript to use ChatGPT for Apps Script?"
    answer: "No, but a little familiarity helps. ChatGPT can write complete scripts from a plain-English description, and you only need to paste, save, and run them. Knowing enough to read the code roughly, such as which sheet name or column it uses, makes fixing small problems much faster."
  - question: "Is GPT-4 better than the free ChatGPT for writing Apps Script?"
    answer: "In our testing, GPT-4 (available to ChatGPT Plus subscribers) produces fewer errors on longer scripts and is better at following detailed requirements. The free GPT-3.5 model handles short, single-purpose scripts well. For anything over about 50 lines, GPT-4 saves noticeable debugging time."
  - question: "Is it safe to run scripts ChatGPT writes?"
    answer: "Read them before running, and test on a copy of your data. Apps Script runs with your Google account's permissions, so a script can send email, edit files, or delete rows. Check the authorization screen to see exactly what access a script is requesting."
  - question: "Why does my custom function show a permission error?"
    answer: "Custom functions used directly in a cell, like =MYFUNCTION(A1), run with restricted permissions and cannot send email or access other files. Move that logic into a regular function run from the editor, a menu, or a trigger instead."
---

Google Apps Script is the most underused automation tool most offices already have. It's built into every Google Sheet, Doc, and Gmail account, it's free, and it can do things that would otherwise need Zapier or a developer: send reminder emails from a spreadsheet, clean up imported data, generate documents from a template, or add a custom menu to a Sheet.

The catch has always been that it requires writing JavaScript. ChatGPT removes most of that barrier. Below is the workflow we use to go from "I wish this sheet did X" to a working script, including the prompts, a real example, and the mistakes ChatGPT reliably makes.

If you work in Excel instead, our guide to [writing VBA macros with ChatGPT](/tutorials/write-excel-vba-macros-with-chatgpt-2023/) covers the same approach for Microsoft Office.

## Step 1: Describe the Task Before You Open ChatGPT

Most bad scripts come from vague prompts. Before asking for code, write down four things:

1. **Where the data lives.** Spreadsheet name, sheet (tab) name, and which columns hold what. "Column A is task name, B is owner email, C is due date, D is status."
2. **What should happen.** "Email the owner of every task that's past due and not marked Done."
3. **When it should happen.** On demand, every morning, or whenever someone edits the sheet.
4. **What to ignore.** Header rows, blank rows, rows marked Done.

Five minutes here saves three rounds of corrections later.

## Step 2: Write a Specific Prompt

Here's the prompt structure that works best for us:

> Write a Google Apps Script for a Google Sheet. The sheet is named "Tasks". Row 1 is a header. Column A is task name, column B is owner email, column C is due date (formatted as a date), column D is status. For every row where the due date is before today and status is not "Done", send an email to the owner with the task name and due date. Skip rows with a blank email. Use getValues() to read all data at once rather than reading cells one by one. Add comments explaining each section.

Three details in that prompt matter more than they look:

- **Naming the sheet** stops ChatGPT from using `getActiveSheet()`, which breaks the moment a trigger runs the script while a different tab is open.
- **Mentioning the header row** prevents the script from trying to email "Owner Email."
- **Asking for `getValues()`** avoids the slow cell-by-cell loop ChatGPT sometimes writes, which can time out on large sheets.

## Step 3: Review the Code

For the prompt above, ChatGPT (GPT-4) returned something close to this:

```javascript
function sendOverdueReminders() {
  // Read all task data in one call
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Tasks');
  const data = sheet.getDataRange().getValues();

  // Compare dates only, not times
  const today = new Date();
  today.setHours(0, 0, 0, 0);

  // Start at 1 to skip the header row
  for (let i = 1; i < data.length; i++) {
    const [task, email, dueDate, status] = data[i];

    if (!email || !(dueDate instanceof Date) || status === 'Done') continue;

    if (dueDate < today) {
      MailApp.sendEmail(
        email,
        'Overdue task: ' + task,
        'Hi,\n\n"' + task + '" was due on ' + dueDate.toDateString() +
        '. Please update its status in the tracker.\n\nThanks!'
      );
    }
  }
}
```

Even if you can't write JavaScript, you can check a script like this. Confirm the sheet name matches yours exactly, the columns are in the order you described, and the condition (`dueDate < today`, `status === 'Done'`) says what you meant. If anything is unclear, paste the script back and ask ChatGPT to explain it line by line.

## Step 4: Paste It into the Apps Script Editor

1. Open your Google Sheet.
2. Go to **Extensions → Apps Script**. A new editor tab opens with an empty `myFunction`.
3. Delete the placeholder and paste ChatGPT's code.
4. Click the **Save** icon and give the project a name.

Before going further, **make a copy of your sheet** and point the script at the copy, or change the email address column to your own address for the first run. A script that emails 200 people by mistake can't be unsent.

## Step 5: Run and Authorize

Select the function name from the dropdown at the top of the editor and click **Run**. The first time, Google asks you to authorize the script. You'll see a warning that the app isn't verified, which is normal for your own scripts. Click **Advanced** and continue.

Read the permission list before accepting. A reminder script should ask to view your spreadsheets and send email as you. If a script you expected to only read data is asking to manage your Drive files, go back and ask ChatGPT why.

## Step 6: Fix Errors with ChatGPT

If the script fails, the execution log at the bottom of the editor shows an error and a line number. Copy the **full error message plus the code** into ChatGPT:

> This script fails with: "TypeError: Cannot read properties of null (reading 'getDataRange')" on line 4. Here is the code: [paste]. What's wrong?

That particular error almost always means the sheet name doesn't match. ChatGPT will usually spot it immediately. Our broader guide to [debugging code with ChatGPT](/tutorials/debug-code-with-chatgpt-2023/) covers this loop in more depth.

## Step 7: Automate It with a Trigger

A script you have to run by hand is only half an automation. To run it every morning:

1. In the Apps Script editor, click the **clock icon (Triggers)** in the left sidebar.
2. Click **Add Trigger**.
3. Choose your function, set the event source to **Time-driven**, pick **Day timer**, and choose a time window.
4. Save.

You can also ask ChatGPT to create the trigger in code or to add a custom menu (`onOpen`) so teammates can run the script from the Sheet's menu bar without opening the editor.

## Other Scripts Worth Asking For

Once the reminder example works, the same approach handles plenty of common jobs:

- **Clean imported data:** trim spaces, standardize capitalization, and split full names into first and last name columns.
- **Generate documents:** fill a Google Docs template with each row's data and save a PDF to a Drive folder.
- **Log form responses:** copy new Google Form submissions into a formatted summary tab and email a notification.
- **Archive old rows:** move rows marked Done more than 30 days ago to an Archive sheet.
- **Pull Gmail into Sheets:** list emails with a specific label, with sender, subject, and date.

For text pattern work inside these scripts, such as extracting order numbers or validating emails, pair this with our guide to [writing regex with ChatGPT](/tutorials/write-regex-with-chatgpt-2023/).

## Common Pitfalls

**Invented methods.** ChatGPT sometimes calls Apps Script functions that don't exist, especially for less common services like Calendar or Forms. If you see "is not a function," ask ChatGPT to rewrite that part using only methods from the official Apps Script documentation.

**Quotas.** Apps Script has daily limits. Consumer Gmail accounts can only email a limited number of recipients per day through scripts (roughly 100 at the time of writing; Workspace accounts get more), and a single run is capped at about six minutes. If you're processing thousands of rows or emails, tell ChatGPT about the volume so it can batch the work.

**Custom function restrictions.** You can ask ChatGPT for a custom function you call from a cell, like `=CLEANPHONE(A2)`. These are great for calculations but can't send email or access other files. Also ask ChatGPT whether a built-in formula already does the job. Sheets functions like `REGEXEXTRACT`, `QUERY`, and `NETWORKDAYS` cover a lot of cases people write scripts for.

**Date and time zones.** Dates read from Sheets carry the spreadsheet's time zone, and the script project has its own. If reminders fire a day early or late, check both settings under File → Settings in Sheets and Project Settings in Apps Script.

**Silent overwrites.** Scripts that write data back with `setValues()` replace whatever is in the range. Always test on a copy first.

## Free ChatGPT or Plus?

The free ChatGPT model handles single-purpose scripts like the example above. For longer scripts, multiple sheets, or anything touching Docs and Drive together, GPT-4 on ChatGPT Plus (about $20/month as of April 2023) makes noticeably fewer mistakes and needs fewer correction rounds. If you're automating one or two tasks, free is fine. If scripting becomes a weekly habit, Plus pays for itself in saved debugging time.

## Wrap-Up

Apps Script plus ChatGPT turns a spreadsheet into a lightweight automation platform without paying for extra software. Be specific about your data, insist on reading it in batches, test on a copy, and paste errors back verbatim. That's most of the skill. Start with one annoying weekly task and let a trigger handle it from then on.
