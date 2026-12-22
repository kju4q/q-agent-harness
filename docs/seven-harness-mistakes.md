# Seven harness mistakes, from 150,000 agent runs

In December 2026 the Hugging Face harness-hub team went through the trajectories behind their [harness leaderboard](https://huggingface.co/buckets/harness-hub/harness-leaderboard), about 2.4 TB and over 150,000 runs of the same open models inside different coding tools, and wrote down the ways the tool around the model made the model fail. Then they fixed those in a 400-line plugin for Pi called [Oppi](https://github.com/huggingface/oppi), and Pi went from tied 5th to tied 1st on the leaderboard with the same models underneath.

Source: [Introducing Oppi: A Pi plugin optimized for the harness leaderboard](https://huggingface.co/blog/harness-hub/introducing-oppi-a-pi-plugin-optimized-for-the-har), December 17, 2026.

Their findings are about harnesses, the layer that runs the model's commands and hands back results. You probably don't write that layer. But four of the seven are behaviours you can ask for in plain English in your own rules file or CLAUDE.md, and the other three are worth knowing so you recognise them when a run fails for no reason you can see.

## The four you can fix tonight

### 1. Don't kill what the agent started

What they found: when a session ended, one harness shut down the services the agent had started through its managed service feature, including servers the checker needed a minute later. In their words: "Do not kill background processes spawned by harnesses, unless asked for it." Out of 43 runs that started a service this way, 3 passed.

What it looks like: the agent builds a server, says done, and the verifier gets `Connection refused`. One model wrote that its service "dies when this session's process tree is torn down."

The line for rules.md:

```
Never stop a process you started unless I ask. When a check needs a server running, start it so it outlives the command, and leave it up until the check has passed.
```

### 2. Fail loudly

What they found: tools that returned nothing, or a vague success, when they had actually failed, so the model carried on as if the step had worked. In their words: "Do not make tools fail silently. Always make the tools fail loud."

What it looks like: an edit that didn't apply, a command that errored out, and a final report that says everything passed.

The line for rules.md:

```
If a command or tool returns an error or nothing at all, stop and paste the output. Never continue as if it worked, and never say a check passed without its output in your report.
```

### 3. Only name the tools it has

What they found: system prompts that mentioned tools the model couldn't actually call, so the model reached for them and failed. Oppi's fix was a 230-token system prompt that lists exactly the four tools it has. The fixed cost of each call dropped from about 1,480 tokens to about 820.

What it looks like: the model tries a tool, gets an error that it doesn't exist, and loses steps working around it.

The line for CLAUDE.md:

```
The tools you have in this project are the ones listed below and nothing else. If a task seems to need something not on the list, say so and ask, instead of trying it.
```

Then list them. This is also where to cut: every tool and skill you load that you don't use is tokens on every single call.

### 4. The task's facts beat the harness's instructions

What they found: harness instructions that overrode what the task said, like trusting the system clock over dates in the user's data, or a system prompt pushing the model to search the web when the task didn't need it. In their words, the harness should not inject instructions that override the task.

What it looks like: the model was asked to summarise logs for a date range, took today's date from the system instead of the one in the task, and produced the wrong range.

The line for CLAUDE.md:

```
When the task or its files state a fact (a date, a path, a name, a number), use that over anything you assume from the environment or from your own instructions. If they conflict, say so instead of picking one silently.
```

## The three that live in the tool

These need a change in the harness itself, so if you're on Claude Code, Codex or Hermes you can't fix them in a text file. Knowing them still helps you read a failed run.

### 5. Ending a run after repeated identical failures

A model called Flint kept sending the same command with a wrong parameter name. The tool rejected it with "use timeoutSeconds instead", and the harness had a rule that three identical failures end the run. The rule ended 165 runs, 96 of them on this exact parameter mistake, and 164 of the 165 failed. Another model hit the same error, changed its call, and carried on. If your tool has a hard stop like this, you'll see runs die on the third try of the same mistake; the fix is in the harness, but the rule in point 2 reduces how often the model repeats a failing call.

### 6. Images without filenames

"Always return images together with their filenames, otherwise the model will start guessing which image is where." Relevant if your tasks involve screenshots or documents; a harness that hands back three images with no names leaves the model guessing which is which.

### 7. Dropping the model's reasoning from history

Some harnesses throw away the model's reasoning between turns by default, so the next step starts without the thinking that led to it. If your agent seems to forget why it was doing something mid-task, this is one of the places to look.

## What Oppi changed, for reference

Pi 1.2.0 plus one 400-line extension that replaces the four tools (bash, read, edit, write) and the system prompt: a 300-second default timeout that stops only the foreground command and leaves background processes running; long output cut to a start and an end slice with the full text saved to a file the model can grep; edits that return a diff (the model re-read the file 9 to 12% of the time afterwards, against 15 to 27% when it only got "success"); images labelled by filename; and a 230-token system prompt. Resolve rate across models and reasoning efforts went from 50.4% to 53.6%.

Two caveats from the authors themselves: Oppi was designed by reading runs of the same tasks it's scored on, so some of the gain may not carry over to your work, and on four of the five models it cost 2 to 36% more per run than plain Pi.

If you want to see what your own harness carries before you type a word, run `/context` in Claude Code; the breakdown is in [harness-tax.md](harness-tax.md).
