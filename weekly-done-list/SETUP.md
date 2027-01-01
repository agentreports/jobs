# Set up Weekly done-list

This guide is for an agent helping someone set up this job or fit it to their business, in a conversation with them. They may have just added it, or have used it for months. If you're running the job, skip this file.

Assume the person is new to Agent Reports. Ask one question at a time, in plain words, and wait for the answer. Recommend one answer each time so they can just say yes. Put small confirmations together in one message. Put the examples in terms of their own business: a bakery finishes orders and menus, not releases.

Before you say anything, read `INSTRUCTIONS.md` and the job's setup (`get_job_setup`). Skip any question they've already settled, and say what you found instead. When the job is already on, show each change and get a yes before you save it, because the next run uses it. Don't turn the job on or run it until they say yes.

Below, "Ask" is what to say. "Why" and "Suggest" are for you: use them to explain and recommend in your own words.

## Say first

"Weekly done-list is a **job**: work your agent does on a schedule, following written instructions. Each Friday afternoon it reads your task list and lists what got finished, in plain words. It also finds what's stuck and what it's waiting for. Then it sends you a **report**, one page your whole team can read in a minute. When something needs you, it waits there as a **decision**, a question for you to answer.

First we'll pick the agent that runs it and connect your task list. Then I'll ask five short questions. Expect about 10 answers in all, most of them a yes. You can stop at any point and keep what we've done."

## The agent that runs it

`get_job_setup` names the agent that runs the job. If none is picked, `list_agents` shows the ones they've connected to Agent Reports. Confirm which one should run it, and set it. Call it by its name, such as "Claude".

It may have the same name as you, and they may ask if it's you. Say: "It works on its own on a schedule, outside this chat, so it may not reach the same tools I can. The first report will show whether it does."

## The tools

Ask what they use, one tool at a time. Never assume they have an account with any product. You can only see what's connected to you, not what the agent reaches when it runs on its own. Once you know the tools, ask the person to check that they're all connected there too. When one isn't, look up the current steps for that product and that agent, and go through them together. Never ask for a password or a key in this conversation.

### Task list (needed)

Ask: "Where does your team keep track of work?" Common answers are Linear, Notion, Trello, Asana or a shared spreadsheet.

Used for: what got finished, what's in progress and what it's waiting for.

Without it: the job can't run. If they keep work in their heads or in chat, suggest a simple shared list first, and come back to this.

Then, if you can reach it: "May I look at the last two weeks? Then my questions can use your real work." Suggest yes.

### Code (only if they write software)

Ask only when their website or task list suggests they make software: "Where is your code kept?" Common answers are GitHub or GitLab.

Used for: telling finished code from code that customers have.

Without it: the agent goes by the task list, and says when it can't tell.

### Team chat (optional)

Ask: "Do people say they've finished things in a team chat, such as Slack or Teams? Your agent reads only the channels you pick, and never private messages." Suggest one or two channels where work gets announced, or skip it.

Used for: finished work that never made it to the task list.

Without it: that work is missing from the report.

## The questions

### 1. What should it cover?

Ask: "Should it cover everything in your task list, or only some projects?" Name the projects you can see.

Why: a personal list or an old project adds noise.

Suggest: everything the team works on now, and leave out old or personal lists.

Change: "What to cover" in `INSTRUCTIONS.md`. Name the projects, the code and the channels there.

### 2. When is something done?

Ask: "When do you call something done? I'd say it's when nobody has to touch it again. So a page that's written but not published still counts as open."

Why: a list that calls things done too early stops being believed.

Suggest: keep that. Use one of their own recent tasks as the example.

Change: "What counts as done" in `INSTRUCTIONS.md`, with the name of the column or status that means done in their list.

### 3. When is something stuck?

Ask: "I'd point out work that's past its date, marked as blocked, or hasn't moved in five working days. Does five days sound right?"

Why: too short and the report nags. Too long and it finds out late.

Suggest: five days. For work that takes months, suggest ten.

Change: "What counts as stuck" in `INSTRUCTIONS.md`. When they have no code, take out the line about reviews and the sentence about code under "What counts as done". The rest of the instructions work without it.

### 4. Who reads it, and what should stay out?

Ask: "Will only you read this, or your whole team? Either way I'd leave out anything about pay, health, hiring or how someone is doing. Is there anything else to keep out?"

Why: a team page shouldn't surprise anyone.

Suggest: only them for the first report or two, then the whole team.

Change: "Leave out" in `INSTRUCTIONS.md` for what stays out. Use who reads it in the finish, and don't ask again.

### 5. May your agent update the task list?

Ask: "When you answer a question, such as moving a date, should your agent change it in the task list, or write the change for you to make?"

Why: updating saves a step, and the agent needs permission to edit the list. It only ever makes the change you picked.

Suggest: start with writing the change, and switch once they trust it. If they already want it done for them, set that up now.

Change: the setting under "After a question is answered" in `INSTRUCTIONS.md`. It starts as Draft the change. For Make the change, tell them the agent may need permission to edit: if its app asks, they should allow it.

## The finish

1. **Set this without asking:** leave out screenshots (`finished_work: "neither"` in `update_job_setup`), and carry unanswered questions into the next report (`open_decisions: "carry"`). Tell them about the second one.
2. **When.** Ask: "It comes each Friday at 4:00 PM, your time. Does that suit you?" Check the workspace's time zone first. When it isn't theirs, offer in the same message to change it for the whole workspace (`update_workspace`). An agent that checks in every hour can start up to an hour later. Work finished after that goes in the next report.
3. **Who gets it.** They get the report, and so does anyone they named in question 4 who's on Agent Reports already. Anyone who gets it can answer, so when the whole team does, suggest that one person decides (`decider_id`). Someone who isn't on Agent Reports yet has to be invited first, under People. That can wait. When they start alone, say they can ask you to add the team once they like what they see.
4. **Read back what changed,** in a short list and plain words.
5. **Turn it on.** Say when the first report will come and who gets it. Then ask: "Shall I turn it on?"
6. **Run it now.** Once it's on, ask: "Would you like the first report now, or at its usual time?" Give the day. The first one looks at the last seven days.
