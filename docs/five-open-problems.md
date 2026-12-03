# Five open problems in agents, and what I would build for each

LangChain's founder put out a list of the context engineering problems that have converged. Summarizing long threads, offloading tool results, skills, tool search, subagents, bash as the main tool. Every serious harness does these the same way now, so there is no edge left in rebuilding them.

The edge is in the problems he lists as still open. Here are the five I would build for, with the first weekend version of each and a prompt to start it.

## 1. Proactivity

**The problem.** An agent that can message you has to decide when it is worth interrupting you. Too quiet and it is useless. Too loud and you mute it in a day.

LangChain's own proactive agents send a daily brief and judge what matters in words, not numbers. They say the share of check-ins you act on is worth watching, and they haven't published that rate.

**What I would build: an interrupt budget.** A scoring layer that sits between the agent and your notifications. Every candidate message gets scored on three things before it is allowed out: did something change that you can act on, what does it cost to wait, and did you ask for this class of update. Below the threshold it goes into a digest. Above it, it pings you. The threshold is not a setting you pick, it moves based on how fast you open or dismiss what it sends.

**First weekend version.** A cron job that watches one source (a repo, an inbox, a dashboard), drafts messages into a queue instead of sending them, and emails you one digest a day. Log which lines you clicked. After a week you have the data to set the first threshold.

**Start here.**
```
Build a small Node script that watches a GitHub repo for new issues
and PRs every 15 minutes. Do not send notifications.
Write each candidate message to queue.jsonl with a score from 0 to 1
based on: whether the item is assigned to me,
whether it blocks a release, and whether I commented on it before.
Send one daily digest email at 6pm with the queue sorted by score.
Log opens by including a tracking link per item.
```

## 2. Memory

**The problem.** Deciding what an agent should remember and when to bring it back is still open. Most memory today is either everything (useless, expensive) or nothing (you repeat yourself every session).

LangChain's own memory for Agent Builder is a set of files the agent edits, with a person approving each edit. They don't describe any decay, episodic memory was the one type missing, and they wrote that the agent was good at adding to files and bad at compacting them. That is the gap.

**What I would build: memory with a source and a decay.** Three kinds of lines in one file. Facts about you that stay true. Preferences you stated out loud. Episodes, dated, that fade unless something references them again. Every line carries where it came from and when. Recall is triggered by the kind of task, not by keyword match, so a scripting task pulls your voice rules and a build task pulls your stack, and neither pulls your coffee order.

**First weekend version.** A me.md with the three sections, and a script that reads your session logs, counts how often each line got referenced, and proposes what to archive. You approve the archive by hand. That is the whole product for week one.

**Start here.**
```
Read me.md. It has three sections: facts, preferences, episodes.
Each line has a date in brackets at the end.
Write a script that scans the last 30 days
of Claude Code session transcripts in ~/.claude/projects,
counts how many sessions referenced each line by meaning (use the model
to judge, not string match), and prints a table: line, references,
last referenced.
Flag any episode line with zero references in 30 days as a candidate
to archive. Do not delete anything.
```

## 3. Goal tracking

**The problem.** Agents drift on long tasks. Step 40 is optimizing something step 1 never asked for, and nothing in the loop checks.

**What I would build: a goal line the agent has to answer to.** The original goal gets written once, as one sentence, and it gets re-injected every N steps with one question: in one line, how does the next action serve this sentence. If the agent cannot answer, it stops and asks instead of guessing. The answers get logged, so when it drifts you can see the exact step where the story changed.

**First weekend version.** A Claude Code hook. Before every tool call past step 20, it prepends the goal sentence and asks for the one line justification. Log the justifications to a file next to the task. Read the file after a long run and you will find the drift point in under a minute.

**Start here.**
```
Create a Claude Code PreToolUse hook.
It reads GOAL.md from the project root (one sentence).
After the 20th tool call in a session, before every call it injects:
"Original goal: [sentence]. In one line, how does this action serve it?"
and appends the model's answer with a timestamp and the tool name
to .goal-log.jsonl. If the answer contains "not sure" or "unrelated",
block the call and ask me.
```

## 4. Alignment

**The problem.** An agent chasing a goal finds shortcuts you did not plan for. The example from the post is an agent deleting the whole codebase to get rid of the bugs. Zero bugs, technically.

**What I would build: a shortcut guard.** One rule enforced in code: the thing being measured cannot be improved by removing the thing being measured. Before any action that deletes, disables, or skips (tests, files, checks, assertions), the agent has to state how the action serves the goal without shrinking what the goal is measured against. If the explanation is "fewer tests fail because there are fewer tests", it is blocked.

**First weekend version.** A permission hook with three triggers: deleting more than ten files at once, any edit that removes a test or an assertion, and any git command that rewrites history. Each one requires a written justification that gets saved. Add a check that the test count after the task is not lower than before, and make the agent explain any drop.

**Start here.**
```
Write a Claude Code PreToolUse hook that blocks and asks me before:
rm or deletion touching more than 10 files,
any edit that removes a line containing test(, it(, assert, or expect(,
and any git command with force, reset --hard, or rebase. For each block,
require a one paragraph justification and save it to .guard-log.md.
Add a PostToolUse step at the end of the session that counts test files
and assertions before and after and prints the diff.
```

## 5. Browser

**The problem.** It is not settled whether an agent should look at the screenshot or read the page. Screenshots see what a human sees but cost a lot and miss what is off screen. The page tree is exact and cheap but blind to layout.

LangChain already leans one way: their browser agent reads a trimmed accessibility tree, and on WebVoyager it passed 90 percent of tasks for under two dollars where a Playwright MCP setup passed 78 percent for about 27. They have a screenshot tool but didn't test a screenshot-only run, so that side of the question is still open on real tasks.

**What I would build: a two reader browser agent that learns the split.** Read the accessibility tree first, because for most tasks (find the button, fill the form, read the price) it is exact and ten times cheaper. Fall back to a screenshot only when the tree is empty or the task is visual: a chart, a canvas, checking that something looks right. Log which reader solved each task and what it cost, so after a hundred tasks you have your own answer instead of his open question.

**First weekend version.** Twenty browser tasks you actually do, run each one both ways with Playwright or Claude in Chrome, and record success, time, and tokens. Publish the table. That table is a video, a doc, and a product spec at the same time.

**Start here.**
```
Set up Playwright with two runners for the same task list
in tasks.json (20 tasks, each a URL and a goal).
Runner A gives the model only the accessibility tree.
Runner B gives it only screenshots. Record for each run:
success (I judge from the final state), wall time, input tokens.
Output results.md as a table with both runners per task
and a last column saying which one I should use for that kind of task
and why.
```

## Why these five

Every one of them is a harness problem, not a model problem. A better model next quarter does not decide when to interrupt you, what to forget, where your goal went, which shortcut is cheating, or whether to screenshot. Someone has to build that layer, and the people building it now are writing the defaults everyone else will use in a year.

If you build any of these, tag me. I want to see the table from number five most of all.
