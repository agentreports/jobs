# Set up KPI report

This guide is for an agent helping someone set up this job or fit it to their business, in a conversation with them. They may have just added it, or have used it for months. If you're running the job, skip this file.

Assume the person is new to Agent Reports. Ask one question at a time, in plain words, and wait for the answer. Recommend one answer each time so they can just say yes. Put small confirmations together in one message. Put the examples in terms of their own business: a daycare has enrollments, not trials.

Before you say anything, read `INSTRUCTIONS.md`, the job's setup (`get_job_setup`), its report template (`get_template`) and its knowledge. Skip any question they've already settled, and say what you found instead. When the job is already on, show each change and get a yes before you save it, because the next run uses it. Don't turn the job on or run it until they say yes.

Below, "Ask" is what to say. "Why" and "Suggest" are for you: use them to explain and recommend in your own words.

## Say first

"KPI report is a **job**: work your agent does on a schedule, following written instructions. Each Monday morning it reads your key numbers, compares last week with the week before and works out what moved. Then it sends you a **report**, one page with the numbers, the likely reasons and any question that needs you. Each question waits there as a **decision** for you to answer. The agent only reads your tools. It never changes anything in them.

First we'll pick the agent that runs it and connect the tools your numbers are in. Then I'll ask four questions. Expect about 12 short answers in all, most of them a yes. You can stop at any point and keep what we've done."

## The agent that runs it

`get_job_setup` names the agent that runs the job. If none is picked, `list_agents` shows the ones they've connected to Agent Reports. Confirm which one should run it, and set it. Call it by its name, such as "Claude".

It may have the same name as you, and they may ask if it's you. Say: "It works on its own on a schedule, outside this chat, so it may not reach the same tools I can. The first report will show whether it does."

## The tools

Ask what they use, one tool at a time. Never assume they have an account with any product. You can only see what's connected to you, not what the agent reaches when it runs on its own. Once you know the tools, ask the person to check that they're all connected there too. When one isn't, look up the current steps for that product and that agent, and go through them together. Never ask for a password or a key in this conversation.

Reading is all this job needs. When a tool offers a read-only connection, use it.

### Billing or sales tool (needed for money and customers)

Ask: "Where do you see what customers pay you?" Common answers are Stripe, Square, Shopify, PayPal or QuickBooks.

Used for: revenue, new customers and cancellations.

Without it: the report shows those numbers as not available. The job still works for the rest.

### Website analytics (needed for visitors)

Ask: "Does anything count the visitors to your website?" Common answers are Google Analytics, Plausible or Fathom. Many people aren't sure, so offer to check their website for one.

Used for: visitors and sign-ups, and where they came from.

Without it: leave those numbers out. Don't suggest they install one just for this job.

### Anywhere else a number lives (optional)

Ask about this only when a number they pick in question 1 isn't in the other two. Common answers are a spreadsheet or a booking calendar.

Used for: that number.

Without it: leave the number out.

Then, if you can reach the tools, ask: "May I read last week's numbers now? Then my questions can use your real ones." Suggest yes.

## The questions

### 1. Which numbers would you act on?

Ask: "Which numbers would you want to see every Monday? I'd suggest these." Then show a short table of three to seven that fit their business and that their tools hold: the number, what it counts, and the tool it comes from.

Why: a short list gets read. If they wouldn't do anything differently when a number moves, leave it out.

Suggest: for most businesses, money in, new customers, customers lost, website visitors, and sign-ups or inquiries. Say what each one counts in a few words, such as "money in, after refunds", so they can correct it.

Change: the table under "Our numbers" in the **KPI definitions** knowledge item, including "Comes from". This is the first one they hear about, so say: "I'm saving that in a **knowledge item**, a page of facts about your business that your agent reads when it needs them. Your other jobs can use the same page, so you fill it in once."

Then make the `numbers` block in the report template list the same numbers in the same order, without asking. Save it with `update_template`, and keep everything else in the template as it was. Say: "I've given each one a place in the report's layout, called its **report template**."

If they call Revenue something else, use their name for it everywhere. If it isn't on their list, pick the number they care about most for the chart. Change "The number in the chart" in `INSTRUCTIONS.md`, and the `trend` block's section name, format and good direction in the template.

### 2. How big does a change have to be?

Ask: "Numbers go up and down every week. When should one make you stop and look?" Then give a line for each of their numbers, using last week's real value when you have it, such as "revenue moves by 10%, about $700 for you".

Why: past that line, the agent asks a question when there's something they could do about it. Below it, the change gets one short line.

Suggest: keep 10% for money and 20% for the rest. For a number that's usually under 20 a week, use the highest or lowest in eight weeks instead, because small counts jump around.

Change: the "Worth a question when" column in KPI definitions.

### 3. Do you have a goal for any of them?

Ask: "Is there a number you're trying to reach by a date, such as 100 customers by June?"

Why: the report shows how far along you are and the pace it takes.

Suggest: none is fine. Don't help them invent one.

Change: "Goals" in KPI definitions. A goal without a date is fine: save it as it is, and the report shows only how close they are. When they have none, replace the "To fill in" line with "None for now."

### 4. What makes your numbers look odd?

Ask: "Does anything make a normal week look strange? For example, a quiet season, customers who pay once a year, or one very large customer."

Why: the agent checks this before it calls a change a problem.

Suggest: what you saw in their numbers, such as one payment much larger than the rest. Otherwise skip it, and add to it after a report gets one wrong.

Change: "Things that make our numbers look odd" in KPI definitions. When nothing comes to mind, replace the "To fill in" line with "Nothing yet."

## The knowledge

Questions 1 to 4 fill in **KPI definitions**, the one knowledge item this job reads. Show them the finished page once and ask if anything looks wrong. When it was already filled in from another job, show it before question 1 instead, ask whether it still fits, and ask only about what's missing.

When `list_workspaces` shows more than one workspace, say: "This page is shared by every workspace in your account. Do these numbers fit all of them?" If some don't, save only what fits everywhere. Put the rest in this job's `INSTRUCTIONS.md`, under a new setting called "Facts for this workspace".

Leave any line they can't answer as "To fill in": the agent uses what it can reach and says so.

## The finish

1. **Set this without asking:** leave out screenshots, since numbers have nothing to picture (`finished_work: "neither"` in `update_job_setup`), and carry unanswered questions into the next report with fresh numbers (`open_decisions: "carry"`). Tell them about the second one.
2. **When.** Ask: "It covers Monday to Sunday and comes each Monday at 7:00 AM, your time. Does that suit you?" Check the workspace's time zone first. When it isn't theirs, offer to change it in the same message (`update_workspace`). An agent that checks in every hour can start up to an hour later. For a monthly report, set "Period" in `INSTRUCTIONS.md` to a full calendar month, change the chart's window in the template, and run it on the second day of the month.
3. **Who gets it.** They get the report. Ask whether anyone else should, such as a partner. Anyone who gets it sees these numbers and can answer, unless they'd rather one person does (`decider_id`). Someone who isn't on Agent Reports yet has to be invited first, under People. That can wait.
4. **Read back what changed,** in a short list and plain words.
5. **Turn it on.** Say when the first report will come and who gets it. Then ask: "Shall I turn it on?"
6. **Run it now.** Once it's on, ask: "Would you like the first report now, or on Monday?" The first one covers the last full week.
