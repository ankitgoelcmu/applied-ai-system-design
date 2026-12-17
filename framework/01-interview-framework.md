# 1. Interview framework

A design interview tests how you think with a customer in front of you. The interviewer wants to see you find the real problem, make choices and defend them.

## The nine steps

| Step | Question you are answering | 60 min | 45 min | 30 min |
|---|---|---|---|---|
| 1. Discovery | What problem is worth solving, and for whom? | 7 | 6 | 5 |
| 2. Requirements and size | What must it do, and how big is it? | 5 | 4 | 3 |
| 3. Approach | What is the simplest thing that could work? | 5 | 4 | 3 |
| 4. Architecture | What are the parts, and how does one request flow? | 10 | 8 | 6 |
| 5. Deep dive | How does the hardest part work? | 10 | 8 | 4 |
| 6. Security and privacy | Who can see and do what? | 6 | 4 | 3 |
| 7. Evaluation | How will we know it is good enough? | 7 | 5 | 3 |
| 8. Cost, latency, reliability | Can we afford it, and what happens when it breaks? | 5 | 3 | 1 |
| 9. Rollout and trade-offs | How do we launch safely, and what did we give up? | 5 | 3 | 2 |
| **Total** | | **60** | **45** | **30** |

Use the 30-minute column when the session also covers your past work. These times are a practice aid, not an official rubric.

If you fall behind, shorten the architecture step. Keep time for evaluation and failure handling, because many candidates never reach them.

## How to open

Do not start with architecture. Say something like this:

> "Before I design anything, I'd like to understand the workflow and what success looks like. I'll ask a few questions, state my assumptions, then walk through a design. Stop me wherever you want more depth."

This shows you have a plan and invites the interviewer to steer.

## How to describe an architecture without a whiteboard

Many of these interviews are spoken only. Follow one request from start to finish:

1. **Name the parts first.** "There are four parts: the app, an orchestrator, a retrieval service and a policy check."
2. **Follow one request.** "A user asks about parental leave. First, we confirm who they are. Then..."
3. **Stop at the risky step.** "The step I'd worry about most is the permission filter. Here's why."
4. **Check in.** "Would you like me to go deeper there, or move to evaluation?"

## How to make a decision out loud

Use four short parts: **choice, reason, cost, trigger to change**.

> "I'd start with hybrid search. Employees search for exact policy codes as well as ideas, so we need keyword and meaning. The cost is a second index to maintain. If testing shows keyword search adds nothing, I'd remove it."

The last part matters. It shows the choice depends on evidence, not preference.

## When you don't know

Say what you know, what you don't, and how you would find out.

> "I haven't run that database at this scale. I'd want to load-test filtered search with our real permission groups before committing."

Guessing with confidence is worse than a clear gap.

## How to close

End with a plan that starts small:

> "In the first two weeks I'd ship a read-only version to one team, with tracing and 100 test cases. Over the quarter I'd add actions, one at a time. I wouldn't build routing or multiple agents yet, because nothing so far shows we need them."

## Mistakes that cost the most

| Mistake | Do this instead |
|---|---|
| Naming products in the first minute | Ask about the workflow first |
| Choosing an agent by default | Start with the simplest approach and say what would change it |
| Treating security as a final slide | Put the permission check in the first diagram |
| "We'll measure accuracy" | Name the task, the metric, the test set and the launch bar |
| Listing every option | Pick one and explain what you gave up |
| Talking for ten minutes straight | Check in after each step |
