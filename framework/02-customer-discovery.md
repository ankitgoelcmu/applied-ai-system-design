# 2. Customer discovery

Customers often ask for a solution ("we want a chatbot"). Your job is to find the problem behind it.

## Seven questions that cover most cases

| Ask | Why it matters |
|---|---|
| Who does this work today, and what are the steps? | Shows where AI helps and where it doesn't |
| How often does it happen, and how long does it take? | Gives you the baseline for value and size |
| What happens when someone gets it wrong? | Sets how much checking you need |
| Which systems hold the data, and who can see what? | Usually the hardest part of the build |
| Does the system only answer, or does it also act? | Actions need approval, undo and audit |
| What have you already tried? | Saves you from proposing it again |
| What would make you call this a success in 90 days? | Turns "better" into a number |

In a short interview, ask four or five of these. Choose the ones whose answers would change your design.

## Turn answers into requirements

| Customer says | You write down |
|---|---|
| "It has to be accurate" | Which errors matter, how often they are acceptable, and who checks |
| "It has to be fast" | Time to first words, and time to a finished task |
| "It has to be secure" | Who can see which data, where it is processed, how long it is kept |
| "We want an agent" | Which decisions change from case to case |

## Know who is in the room

| Person | Cares about | Bring them |
|---|---|---|
| Business sponsor | Outcome and date | One metric and its baseline |
| Daily user | Less tedious work | A demo on their own examples |
| Security lead | Data exposure and access | A data-flow diagram and the permission model |
| Platform team | What they must run at 3 a.m. | Ownership, alerts and a rollback plan |
| Finance | Cost that grows with usage | Cost per completed task, with a cap |

## Set the scope

End discovery by saying back what you heard:

> "So the goal is to cut handling time for return requests, starting with one region. The agent can look up orders and propose a refund. Refunds above a limit go to a person. We'll call it a success if handling time drops by 30% and refund errors don't go up. Is that right?"

Also say what is **out** of scope. It prevents most arguments later.

## Signs the project isn't ready

- Nobody can say what a correct answer looks like.
- The source data is wrong or out of date, and no one owns it.
- The process changes every week.
- No one will use the output to make a decision.

Say so early. Fixing the data first is a valid recommendation.
